These are notes on how to make a Canoe backend server, based on Ubuntu 16.04 LTS.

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
		proxy_pass https://localhost:1884;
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

Then do the dance with certbot to get Letsencrypt cert installed in Nginx, typically:
```
sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install python-certbot-nginx 

sudo certbot --nginx
```
Then we install a post hook to copy renewed certs into VerneMQ, put this in `sudo nano /etc/letsencrypt/renewal-hooks/deploy/copyvernemq.sh`:
```
#!/bin/sh
echo "Letsencrypt renewal hook running..."
echo "RENEWED_DOMAINS=$RENEWED_DOMAINS"
echo "RENEWED_LINEAGE=$RENEWED_LINEAGE"

if grep --quiet "getcanoe.io" <<< "$RENEWED_DOMAINS"; then
  > /etc/vernemq/chain.pem
  > /etc/vernemq/cert.pem
  > /etc/vernemq/privkey.pem
  cat $RENEWED_LINEAGE/chain.pem > /etc/vernemq/chain.pem
  cat $RENEWED_LINEAGE/cert.pem > /etc/vernemq/cert.pem
  cat $RENEWED_LINEAGE/privkey.pem > /etc/vernemq/privkey.pem
  systemctl restart vernemq
  echo "VerneMQ keys updated and VerneMQ restarted"
fi
```

Of course, change "getcanoe.io" to your own domain name. Another option is to directly refer to the pem files at their live locations, but then you need to give the vernemq user read access to the `/etc/letsencrypt/blabla`.

## VerneMQ
```
wget https://bintray.com/artifact/download/erlio/vernemq/deb/xenial/vernemq_1.3.1-1_amd64.deb
sudo dpkg -i vernemq_1.3.1-1_amd64.deb
```
Add section at end of `/etc/vernemq/vernemq.conf`:

```
listener.wss.cafile = /etc/vernemq/chain.pem
listener.wss.certfile = /etc/vernemq/cert.pem
listener.wss.keyfile = /etc/vernemq/privkey.pem
listener.wss.default = 0.0.0.0:1884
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
As you can see we use MQTT over WSS and we use auth via postgres diversity plugin, not passwd.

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
...

# Canoed
Make a user canoed and change to that user.
Get canoed from git: `git clone git@github.com:getcanoe/canoed.git`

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
Run `canoed --initialize` to create proper tables in Postgres and add the MQTT user for canoed.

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
LimitNOFILE=500000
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
Do the dance:
```
sudo touch /etc/systemd/system/canoed.service   
sudo chmod 664 /etc/systemd/system/canoed.service   
sudo nano /etc/systemd/system/canoed.service
sudo service canoed start
sudo systemctl enable canoed
```
