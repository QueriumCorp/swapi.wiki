To deploy swapi on an AWS server (EC2 instance), complete the following tasks
1. Setting up Nginx
1. Installing node and npm
2. Configuring SSH Key for GitHub
2. Cloning swapi from GitHub
4. Installing swapi modules
4. Setting up PM2
5. Configure Nginx to swapi

# Setting up Nginx
NGINX acts as a layer (Reverse Proxy Server) between the outside world and swapi. Benefits of having this layer are load balancing, horizontal scalability, TLS termination, etc.
1. Download nginx signing key to verify installation package
```
sudo wget https://nginx.org/keys/nginx_signing.key
```
2. [Optional] Update ubuntu repository information
```
sudo apt-get update
```
3. Add the key in apt
```
sudo apt-key add nginx_signing.key
```
4. Acquire the ubuntu code name: ubuntu 20.4 -> focal
```
lsb_release -a
```
5. Add the nginx Open Source source in the apt source
```
sudo vim /etc/apt/sources.list.d/nginx.list
```
6. Copy paste the following line and replace <CODENAME> by 3.a
```
deb https://nginx.org/packages/mainline/ubuntu/ <CODENAME> nginx
deb-src https://nginx.org/packages/mainline/ubuntu/ <CODENAME> nginx
```
7. Update repository index for apt
```
sudo apt update
```
8. Install nginx
```
sudo apt install nginx
```
9. Check status of nginx
```
sudo systemctl status nginx
```
10. [Optional] Configure nginx to start on boot. If it doesn't say "enabled" in the status on Step 9, run this command to enable it
```
sudo systemctl enable nginx
```
11. Verify that Nginx is up and running
```
curl -I 127.0.0.1
```
## References
- [Why should I use a Reverse Proxy if Node.js is Production-Ready?](https://web.archive.org/web/20190821102906/https://medium.com/intrinsic/why-should-i-use-a-reverse-proxy-if-node-js-is-production-ready-5a079408b2ca)
- [Fastify Recommendations](https://www.fastify.io/docs/latest/Guides/Recommendations/#kubernetes)
- [Installing NGINX Open Source](https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/?_bt=569896972766&_bk=&_bm=&_bn=g&_bg=134035122191&gclid=Cj0KCQiAubmPBhCyARIsAJWNpiPH9tv6x813PIF8UHtFE9WUjZhWM2I4Kq0aY9kCn1rBybA9l4WAnr0aAvfnEALw_wcB)
- [Tutorial: Setting Up NGINX and NGINX Plus as a Web Server and Reverse Proxy in AWS](https://www.nginx.com/blog/setting-up-nginx/)

# Installing NodeJS
Ubuntu apt package manager doesn't have the latest Node.JS. We have to install the latest Node.JS version via an installation script from NodeSource.
1. Change into your home directory
```
cd ~
```
2. Download the installation script. Check [NodeSource Documentation](https://github.com/nodesource/distributions/blob/master/README.md) for available versions.
```
curl -sL https://deb.nodesource.com/setup_16.x -o nodesource_setup.sh
```
3. Add the [Personal Package Archive](https://help.ubuntu.com/stable/ubuntu-help/addremove-ppa.html.en) (PPA) into you package manager. It will also update your local package cache automatically
```
sudo bash nodesource_setup.sh
```
4. [Optional] Missing certbot error
```
Error:
E: The repository 'http://ppa.launchpad.net/certbot/certbot/ubuntu focal Release' does not have a Release file
Fix:
sudo apt-add-repository -r ppa:certbot/certbot
```
5. Install the Node.JS package
```
sudo apt install nodejs
```
6. Install node and npm
```
sudo apt install nodejs
```
7. Verify node (v16.13.2) and npm (8.1.2)
```
node -v
npm -v
```
##
References
- [Missing certbot release file](https://stackoverflow.com/questions/60249177/e-the-repository-http-ppa-launchpad-net-certbot-certbot-ubuntu-focal-release)
- [How To Install Node.js on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04)
- [How To Set Up a Node.js Application for Production on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04)

# Configuring SSH Key for GitHub
There are a couple of ways to connect to GitHub using HTTPS and SSH. Here we are going to use SSH, so we don't have to enter credentials every time when we need to push new version.

Use the same public-private key pairs used by ai servers. The public key of this pair is associated with Evan's GitHub account. In the future it should be in the Querium account. 
1. Go to ai00 and copy a private key, called "github_rsa" from ~/.ssh
2. Paste github_rsa under ~/.ssh on the aws server
3. Make sure the ssh-agent is started
```
eval `ssh-agent -s`
```
4. Add the private key to ssh-agent
```
ssh-add ~/.ssh/github_rsa
```

# Cloning swapi from GitHub
1. Create a directory, called repos
```
mkdir /home/ubuntu/repos
```
2. Change to the directory
```
cd /home/ubuntu/repos
```
3. Clone the swapi repo
```
git clone git@github.com:QueriumCorp/swapi.git
```
4. [Optional] If git fails with permission error, SSH agent may be missing the key to GitHub. The following commands could help
```
eval "$(ssh-agent -s)" <- start the agent
ssh-add -l -E sha256 <- list the keys 
ssh-add ~/.ssh/github_rsa <- add the gitHub key. More info can be found in Section "Configuring SSH Key for GitHub".
```

# Installing swapi modules
1. Change into the swapi directory
```
cd /home/ubuntu/repos/swapi
```
2. Install swapi modules
```
npm i
```

# Setting up PM2
"PM2 is a daemon process manager that will help you manage and keep your application online."
1. Install pm2 globally
```
sudo npm i pm2@latest -g
```
2. Start, daemonize, and monitor swapi
```
cd /home/ubuntu/repos/swapi
pm2 start server.js

// Find the service ID
pm2 list

// Restart the service
pm2 restart <id|name>
```
3. To make sure pm2 starts on boot, generate a startup script to launch pm2
```
pm2 startup systemd
```
4. Copy/paste the last line generated on the previous step. It should be the following
```
sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u ubuntu --hp /home/ubuntu
```
5. Save the pm2 process list and corresponding environments
```
pm2 save
```
6. Start the service with systemctl
```
sudo systemctl start pm2-ubuntu
```
7. [Optional] If you encounter error on the previous step, reboot EC2
```
sudo reboot
```

## References
- [How To Set Up a Node.js Application for Production on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-20-04)
- [PM2 Process Management Quick Start](https://pm2.keymetrics.io/docs/usage/quick-start/)

# Logrotate
The swapi log file is located at /home/ubuntu/.pm2/logs/swapi_log.json. To make sure the log does get too big, manage it by the logrotate service:
1. Create a logrotate file
```
sudo vim /etc/logrotate.d/swapi
```
2. Define a setting as show below
```
# logrotate file for /home/ubuntu/.pm2/logs/swapi_log.json
/home/ubuntu/.pm2/logs/swapi_log.json {
    weekly
    rotate 4
    compress
    delaycompress
}
```
3. Test the setting
```
logrotate -d /etc/logrotate.d/swapi
```

## Reference
- [More about logrotate](https://www.tecmint.com/install-logrotate-to-manage-log-rotation-in-linux/)

# Configure Nginx to swapi
1. Create a swapi configuration file
```
sudo touch /etc/nginx/sites-available/swapi.conf
vim /etc/nginx/sites-available/swapi.conf
```
2. Copy/paste one of the following settings into the configuration depending on Nginx expecting HTTP (listen 80) or HTTPS (listen 443 ssl). If we have a load balancer that handles HTTPS and forwards HTTP, use the setting for HTTP
```
# HTTP configuration - listen on 80
server {
	listen 80;

	# Make site accessible from https://qq-stepwise-api.querium.com
	server_name qq-stepwise-api.querium.com;

	root /var/www;
	index index.html index.htm;
	keepalive_timeout 70;
	
	location / {
		set $cors '';
		if ($http_origin ~ '^https?://(localhost|qq-stepwise-api\.querium\.com)') {
			set $cors 'true';
		}
		if ($cors = 'true') {
			add_header 'Access-Control-Allow-Origin' "*";
			add_header 'Access-Control-Allow-Credentials' 'true';
			add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, OPTIONS';
			add_header 'Access-Control-Allow-Headers' 'Accept,Authorization, Cache-Control, Content-Type,DNT,If-Modified-Since,Keep-Alive,Origin,User-Agent, X-Requested-With';
			# Required to be able to read Authorization header in frontend
			#add_header 'Access-Control-Expose-Headers' 'Authorization';
		}
			
		if ($request_method = 'OPTIONS') {
			#  Tell client that this pre-flight info is valid for 20 days
			add_header 'Access-Control-Max-Age' 1728000;
			add_header 'Content-Type' 'text/plain charset=UTF-8';
			add_header 'Content-Length' 0;
			return 204;
		}

		# First attempt to serve request as file, then
		# as directory, then fall back to index.html
		# try_files $uri $uri/ /index.html;
		# Uncomment to enable naxsi on this location
		# include /etc/nginx/naxsi.rules
		proxy_set_header Host $host;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header X-Forwarded-Proto $scheme;

		# Fix the “It appears that your reverse proxy set up is broken" error.
		proxy_pass http://localhost:3000;
	}

	location /doc/ {
		alias /usr/share/doc/;
		autoindex on;
		allow 127.0.0.1;
		deny all;
	}
}
```
***

```
# HTTPS configuration - listen on 443 or ssl
server {
	listen 443 ssl;

	root /var/www;
	index index.html index.htm;
	keepalive_timeout 70;

	# Your SSL/TLS certificate (chain) and secret key in the PEM format
	ssl_certificate /etc/ssl/star_querium_com.crt;
	ssl_certificate_key /etc/ssl/star_querium_com.key;

	# A generic best practice baseline for based
	# on https://ssl-config.mozilla.org/
	ssl_session_timeout 5m;

	# Specify the protocols that NGINX accepts
	ssl_protocols SSLv3 TLSv1 TLSv1.1 TLSv1.2;
	ssl_ciphers "HIGH:!aNULL:!MD5 or HIGH:!aNULL:!MD5:!3DES";
	ssl_prefer_server_ciphers on;

	# Make site accessible from https://qq-stepwise-api.querium.com
    server_name qq-stepwise-api.querium.com;
	location / {
		set $cors '';
		if ($http_origin ~ '^https?://(localhost|qq-stepwise-api\.querium\.com)') {
			set $cors 'true';
		}
		if ($cors = 'true') {
			add_header 'Access-Control-Allow-Origin' "*";
			add_header 'Access-Control-Allow-Credentials' 'true';
			add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, OPTIONS';
			add_header 'Access-Control-Allow-Headers' 'Accept,Authorization, Cache-Control, Content-Type,DNT,If-Modified-Since,Keep-Alive,Origin,User-Agent, X-Requested-With';
			# Required to be able to read Authorization header in frontend
			#add_header 'Access-Control-Expose-Headers' 'Authorization';
		}
			
		if ($request_method = 'OPTIONS') {
			#  Tell client that this pre-flight info is valid for 20 days
			add_header 'Access-Control-Max-Age' 1728000;
			add_header 'Content-Type' 'text/plain charset=UTF-8';
			add_header 'Content-Length' 0;
			return 204;
		}

		# First attempt to serve request as file, then
		# as directory, then fall back to index.html
		# try_files $uri $uri/ /index.html;
		# Uncomment to enable naxsi on this location
		# include /etc/nginx/naxsi.rules
		proxy_set_header Host $host;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header X-Forwarded-Proto $scheme;

		# Fix the “It appears that your reverse proxy set up is broken" error.
		proxy_pass http://localhost:3000;
	}

	location /doc/ {
		alias /usr/share/doc/;
		autoindex on;
		allow 127.0.0.1;
		deny all;
	}
}

server {
    listen 80;
    server_name qq-stepwise-api.querium.com;
    rewrite ^/(.*) https://qq-stepwise-api.querium.com/$1 permanent;
}
```
3. Unlink the default configuration
```
sudo unlink /etc/nginx/sites-enabled/default
```
4. Create a symbolic link in sites-enabled to the swapi.conf
```
sudo ln -s /etc/nginx/sites-available/swapi.conf
/etc/nginx/sites-enabled/swapi.conf
```
5. Test the configuration
```
sudo service nginx configtest
```
6. Restart Nginx
```
sudo service nginx restart
```

## References
- [How To Set Up a Node.js Application for Production on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-20-04)
- [Setting Up an Nginx Revers Proxy](https://phoenixnap.com/kb/nginx-reverse-proxy)