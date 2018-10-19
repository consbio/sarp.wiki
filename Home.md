# Server setup

## Server
* Create an EC2 micro server based on Ubuntu 18.04 LTS
* Set root volume to have 100 GB of space
* Create an elastic IP and assign to that instance



## Setup accounts and directories

Create user for the application 
* `sudo adduser app --disabled-password`
* `sudo usermod -a -G www-data app`
* `sudo usermod -a -G www-data ubuntu`

* `sudo mkdir /sarp`
* `sudo mkdir /sarp/tiles`
* `sudo chown -R app:www-data /sarp`


## Install and build mbtileserver

* Install go 1.10 according to the installation instructions on the Golang site: https://github.com/golang/go/wiki/Ubuntu
* note: `go get` installs to ~/go` by default
* `sudo su app`
* `go get https://github.com/consbio/mbtileserver`, this installs `mbtilserver` to `~/go/bin/mbtileserver`
* edit `~/.profile`: add this line: `PATH="$HOME/go/bin:$PATH"`

Old-FIXME:
* as ubuntu user: `cd /opt` 
* `sudo mkdir go`
* `sudo chown -R app:www-data go`
* `sudo su app`
* make directories: go/src, go/pkg, go/bin
* make directory go/src/github.com/consbio and cd to that dir
* `git clone https://github.com/consbio/mbtileserver`
* cd into that repo, and `go build .`

## Setup services
As `ubuntu` user from within repository root (TODO: need repo in different dir than app user home):
* `sudo cp deploy/service/* /etc/systemd/system/`

Verify that each service runs properly.  For each service name in `deploy/service/<service_name>.service`
* `sudo service <service_name> start`
* `sudo service <service_name> status` (look for errors or success)
* `sudo service <service_name> stop`