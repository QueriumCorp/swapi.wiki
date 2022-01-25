To deploy swapi on an AWS server (EC2 instance), complete the following tasks
1. Setting up Nginx
1. Installing node and npm
2. Configuring SSH Key for GitHub
2. Cloning swapi from GitHub
4. Installing swapi modules
5. Install a process manager (PM2) for Node.JS applications

# Setting up Nginx
NGINX acts as a layer (Reverse Proxy Server) between the outside world and swapi. Benefits of having this layer are load balancing, horizontal scalability, TLS termination, etc.
1. Download nginx signing key to verify installation package
```
sudo wget https://nginx.org/keys/nginx_signing.key
```
2. [Update ubuntu repository information] - optional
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
10. [Configure nginx to start on boot] - optional. If it doesn't say "enabled" in the status on Step 9, run this command to enable it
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
4. [Missing certbot error]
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



# Installing swapi modules
xxx

