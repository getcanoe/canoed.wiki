These are notes on how to make a Canoe backend server, based on Ubuntu 16.04 LTS.

This setup is for Canoe version 1.0.0 that relies on Nginx to be proxy in front of VerneMQ so that all traffic goes over port 443.

NOTE: If you want for Canoe 0.3.7, you need to have VerneMQ serve WSS publically on port 1884 also. And if you want to serve Ben's wallet (he uses regular TCP right now) you also need the SSL listener added publically on port 1885.

## Linux stuff

According to cryptocode, the rai_node seems to consume a lot of file descriptors on some OS's. His advice is to perform the following sysctl changes to decrease timout for lingering time_wait connections and enable recycling of sockets in that state.

Edit `/etc/sysctl.conf` and then apply with `sudo /sbin/sysctl -p`:
```
net.ipv4.tcp_fin_timeout = 20
net.ipv4.tcp_tw_recycle = 1
net.ipv4.tcp_tw_reuse = 1
```

We also want higher limits for open files, so we edit `/etc/security/limits.conf` and add: 
```
# Raise for both rai_node, canoed and vernemq
canoed    -    nofile      65536
vernemq   -    nofile      65536
```

## Nginx, Redis, Letsencrypt
First we install a bunch of standard stuff, nginx, redis and letsencrypt.
```
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install nginx redis-server
```
Then add a default site config for nginx:

```
server {
        listen 80 default_server;
        listen [::]:80 default_server;
        server_name test.getcanoe.io;
        return 301 https://$host$request_uri;
}

server {
	# SSL configuration
	listen 443 ssl default_server;
	listen [::]:443 ssl default_server;
	root /var/www/html;
	index index.html;
	server_name test.getcanoe.io;

	location / {
		# First attempt to serve request as file, then
		# as directory, then fall back to displaying a 404.
		try_files $uri $uri/ =404;
	}

	# VerneMQ proxy
	location /mqtt {
		proxy_pass http://localhost:1884;
		proxy_http_version 1.1;
		proxy_set_header Upgrade $http_upgrade;
		proxy_set_header Connection "Upgrade";
	}

	location ~ /\. {
		deny all;
	}

	# Canoed RPC
	location /rpc {
		proxy_pass_header Authorization;
		proxy_pass http://localhost:8180/rpc;
		proxy_set_header Host $host;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		add_header 'Access-Control-Allow-Origin' '*';
		proxy_http_version 1.1;
		proxy_set_header Connection "";
		proxy_buffering off;
		client_max_body_size 0;
		proxy_read_timeout 36000s;
		proxy_redirect off;
		proxy_ssl_session_reuse off;
	}
}
```
Change the `server_name` value to your domain.
Then do the dance with certbot to get Letsencrypt cert installed in Nginx, typically:
```
sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install python-certbot-nginx 

sudo certbot --nginx
```

## VerneMQ
```
wget https://bintray.com/artifact/download/erlio/vernemq/deb/xenial/vernemq_1.3.1-1_amd64.deb
sudo dpkg -i vernemq_1.3.1-1_amd64.deb
```
Add section at end of `/etc/vernemq/vernemq.conf`:

```
listener.tcp.default = 127.0.0.1:1883
listener.ws.default = 127.0.0.1:1884
plugins.vmq_passwd = off
plugins.vmq_acl = off
plugins.vmq_diversity = on
vmq_diversity.auth_postgres.enabled = on
vmq_diversity.postgres.host = 127.0.0.1
vmq_diversity.postgres.port = 5432
vmq_diversity.postgres.user = canoe
vmq_diversity.postgres.password = secretpassword1
vmq_diversity.postgres.database = canoe
```
As you can see we use MQTT over WS, and also regular TCP for local use from canoed, and we use auth via postgres diversity plugin, not passwd.
Now let's run vernemq via systemd, so create `/etc/systemd/system/vernemq.service`:
```
[Unit]
Description=VerneMQ
After=network.target

[Service]
WorkingDirectory=/usr/lib/vernemq
ExecStart=/usr/sbin/vernemq start
ExecStop=/usr/sbin/vernemq stop
User=vernemq
Type=forking
Restart=always
RestartSec=45
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```
Now add it:

```
sudo systemctl daemon-reload
sudo systemctl enable vernemq.service
sudo systemctl start vernemq.service
```

Check status with `sudo systemctl status vernemq`. If you get some problem enabling the service, you may need to run `sudo update-rc.d -f vernemq remove` and do `sudo systemctl disable vernemq.service && sudo systemctl enable vernemq.service`, to get things in order.

## Nodejs
```
curl -sL https://deb.nodesource.com/setup_8.x -o nodesource_setup.sh
sudo bash nodesource_setup.sh
sudo apt-get install nodejs
```

## PostgreSQL
```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt xenial-pgdg main" >> /etc/apt/sources.list'
wget --quiet -O - http://apt.postgresql.org/pub/repos/apt/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install postgresql-9.6 postgresql-contrib-9.6
```
Then you need to do some manual steps, setting password for the "postgres" db user, and the "canoe" db user, etc

```
sudo -u postgres createuser canoe
sudo -u postgres createdb canoe
sudo -u postgres psql
\password postgres
alter user canoe with encrypted password 'secretpassword1';
grant all privileges on database canoe to canoe;
\list
\connect canoe
CREATE EXTENSION pgcrypto;
\q
```
# Nano node
Make a user canoed and change to that user. We run both the canoed daemon and the rai_node under this user.
There are many guides on how to setup a node ([for example this](https://github.com/nanocurrency/raiblocks/wiki/Build-rai_node-samples)). The node has to do a callback to canoed. Change the following lines in `/home/canoed/RaiBlocks/config.json`:
```
        "callback_address": "127.0.0.1",
        "callback_port": "8180",
        "callback_target": "/callback",
```
We like to run the node via systemd, so add `/etc/systemd/system/rai_node.service`:
```
[Unit]
Description=Nano node service
After=network.target

[Service]
User=canoed
WorkingDirectory=/home/canoed
LimitNOFILE=65536
ExecStart=/home/canoed/rai_node --daemon
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
The above presumes you run it under the canoed user and that the binary is at `/home/canoed/rai_node`.

# Canoed
Change to the canoed user and go to `/home/canoed`.
Get the canoed daemon from git: `git clone git@github.com:getcanoe/canoed.git`

Add conf file `/home/canoed/canoed/canoed.conf`

```
{
  "logging": {
    "level": "debug"
  },
  "debug": true,
  "server": {
    "port": 8180
  },
  "rainode": {
    "host": "[::1]",
    "port": 7076
  },
  "postgres": {
    "user": "canoe",
    "host": "localhost",
    "database": "canoe",
    "password": "secretpassword1",
    "port": 5432
  },
  "redis": {
    "host": "localhost",
    "port": 6379
  },
  "mqtt": {
    "url": "tcp://localhost",
    "options": {
      "clientId": "canoed",
      "username": "canoed",
      "password": "secretpassword2"
    },
    "subacl": "[{\"pattern\": \"#\"}]",
    "pubacl": "[{\"pattern\": \"#\"}]",
    "block": {
      "opts": {
        "qos": 2,
        "retain": false
      }
    }
  }
}
```
Run `npm install` to get needed dependencies. Now run `canoed --initialize` to create proper tables in Postgres and add the MQTT user for canoed.

Make a systemd service for it, `/etc/systemd/system/canoed.service`:
```
[Unit]
Description=Canoed
Documentation=https://github.com/gokr/canoed
After=network.target httpd.service nano_node.service

[Service]
User=canoed
WorkingDirectory=/home/canoed/canoed
ExecStart=/home/canoed/canoed/canoed
LimitNOFILE=65536
KillMode=mixed
KillSignal=SIGTERM
Restart=always
RestartSec=2s
NoNewPrivileges=yes
StandardOutput=syslog+console
StandardError=syslog+console

[Install]
WantedBy=multi-user.target
```
Do the dance to get it running:
```
sudo systemctl daemon-reload
sudo systemctl enable canoed.service
sudo systemctl start canoed.service
```
