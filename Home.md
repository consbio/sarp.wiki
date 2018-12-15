# Server setup

## Server
* Create an EC2 micro server based on Ubuntu 18.04 LTS
* Set root volume to have 100 GB of space
* Create an elastic IP and assign to that instance
* Create a 4 GB swap file according to instructions here: https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04
```
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```
* Add this to `/etc/fstab`: `/swapfile none swap sw 0 0`


## Setup accounts and directories

Create user for the application 
* `sudo adduser app --disabled-password`
* `sudo usermod -a -G www-data app`
* `sudo usermod -a -G www-data ubuntu`

* `sudo mkdir /var/www/sarp`
* `sudo mkdir /var/www/sarp/tiles`
* `sudo mkdir /var/www/sarp/site`
* `sudo chown -R app:www-data /var/www/sarp`


## Install and build mbtileserver

* Install go 1.10 according to the installation instructions on the Golang site: https://github.com/golang/go/wiki/Ubuntu
* note: `go get` installs to ~/go` by default
* `sudo su app`
* `go get https://github.com/consbio/mbtileserver`, this installs `mbtilserver` to `~/go/bin/mbtileserver`
* edit `~/.profile`: add this line: `PATH="$HOME/go/bin:$PATH"`

## Install `nodejs`:
* `wget -qO- https://deb.nodesource.com/setup_8.x | sudo -E bash -`
* `sudo apt-get install -y nodejs`

## Install nginx
Basic instructions here: https://medium.com/@jgefroh/a-guide-to-using-nginx-for-static-websites-d96a9d034940
and here: https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04

* `sudo apt-get update && sudo apt-get install nginx`
* `sudo ufw allow 'Nginx Full'`
* remove the default config file: `sudo rm /etc/nginx/sites-enabled/default`
* copy `/deploy/nginx.conf` in the repo directory and rename to `/etc/nginx/sites-available/sarp`
* `sudo ln -s /etc/nginx/sites-available/sarp /etc/nginx/sites-enabled/`
* `sudo systemctl restart nginx`

## Setup services
As `ubuntu` user from within repository root (TODO: need repo in different dir than app user home):
* `sudo cp deploy/service/* /etc/systemd/system/`

Verify that each service runs properly.  For each service name in `deploy/service/<service_name>.service`
* `sudo service <service_name> start`
* `sudo service <service_name> status` (look for errors or success)
* `sudo service <service_name> stop`


## Copying tiles up
* on local (dev) machine: `scp sarp_summary.mbtiles sarp:/tmp`
* on remote machine (as `ubuntu` user): `sudo chown app:www-data /tmp/*.mbtiles`
* `sudo mv /tmp/*.mbtiles /var/www/sarp/tiles`


## Clone the repository
* `sudo su app`
* `cd ~`

Temporary (while repo is private): add a deploy key
* `ssh-keygen -t rsa -b 4096` (accept defaults)
* `cat ~/.ssh/id_rsa.pub`, copy to clipboard, and paste into a new deploy key at github

* `git clone git@github.com:consbio/sarp.git`


## Build and deploy frontend (needed after code updates)
* `sudo su app`
* `cd ~/sarp/ui`
* `npm install`
* `npm run deploy`



