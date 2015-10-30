# Instructions for CentOS 6.4 x86_64
    * The image used for instructions is the minimal install

## Required Packages
    * git
    * python-setuptools
    * python2-devel
    * mysql-devel
    * wget
    * vim

## Apache
    1. yum install httpd
    2. yum install mod_wsgi
    3. chkconfig httpd on
    4. service httpd start

## Redis
    1. yum groupinstall -y 'Development Tools'
    2. cd /opt
    3. wget http://download.redis.io/releases/redis-2.8.10.tar.gz
    4. tar -xzvf redis-2.8.10.tar.gz
    5. cd redis-2.8.10/deps
    6. make hiredis  jemalloc  linenoise  lua
    7. cd ..
    8. make
    9. src/redis-server & # This is a development only way of running the server
                          # We definitely need to figure out a production way of running redis
    10. Ctrl-C to get back to bash

## MySQL
    1. yum install mysql-server
    2. chkconfig mysqld on
    3. service mysqld start
    4. mysqladmin -u root password 'tempdbpw'

## Installing SPS Backend
    1. cd /opt
    2. git clone https://user@github.com/drulang/sps
    3. cd sps/be
    4. make env
    5. make spsdb
    6. cp /opt/sps/be/spsbe.conf /etc/httpd/conf.d
    7. cp /opt/sps/be/sps.ini /etc
    8. Edit /etc/sps.ini file and set pointers 
    9. service httpd restart