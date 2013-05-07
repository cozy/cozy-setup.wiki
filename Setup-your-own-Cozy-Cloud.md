## Quick install for Debian Ubuntu (with scripts)

To setup Cozy Cloud on a remote server, download the fabfile and run it:

    apt-get install python python-pip
    sudo pip install fabric fabtools
    wget https://raw.github.com/mycozycloud/cozy-setup/master/fabfile.py
    fab -H user@ip:port install

If you encounter any troubles while installing your Cozy Cloud, you can contact us through the [[issue page|https://github.com/mycozycloud/cozy-setup/issues]], send a mail to contact@cozycloud.cc or via IRC on #cozycloud.

## All installation steps for Debian/Ubuntu (without scripts)

### Tools

Update your system packages to the latest versions :

    apt-get update
    apt-get upgrade

Install packages required for building, configuring and starting the Cozy stack:

    apt-get install python python-setuptools python-pip openssl
    apt-get install libssl-dev libxml2-dev libxslt1-dev build-essential git sudo

### Install Node.js (Execution environment)

    wget http://nodejs.org/dist/v0.8.9/node-v0.8.9.tar.gz
    tar -xzf node-v0.8.9.tar.gz
    make
    make install
    rm -rf node-v0.8.9*

### Install Supervisor (Daemonizer)

    apt-get install supervisor

### Install CouchDB (database)

    wget http://apache.mirrors.multidist.eu/couchdb/1.2.1/apache-couchdb-1.2.1.tar.gz
    tar -xzvf apache-couchdb-1.2.1.tar.gz
    cd apache-couchdb-1.2.1
    ./configure 
    make
    make install
    rm -rf apache-couchdb-1.2.1
    rm -rf apache-couchdb-1.2.1.tar.gz

    adduser couchdb --home /usr/local/var/lib/couchdb
    chown -R couchdb:couchdb /usr/local/etc/couchdb
    chown -R couchdb:couchdb /usr/local/var/lib/couchdb
    chown -R couchdb:couchdb /usr/local/var/log/couchdb
    chown -R couchdb:couchdb /usr/local/var/run/couchdb
    chmod 0770 /usr/local/var/lib/couchdb
    chmod 0770 /usr/local/var/log/couchdb
    chmod 0770 /usr/local/var/run/couchdb

#### Daemon

Create supervisor configuration for CouchDB */etc/supervisor/conf.d/couchdb.conf* :

    [program:couchdb]
    autorestart=true
    autostart=true
    command=couchdb
    environment=HOME=/usr/local/var/lib/couchdb
    redirect_stderr=true

Run 
    
    supervisorctl update

### Install Redis (Key-Value store)

    adduser redis --home /var/lib/redis

    mkdir /var/lib/redis
    mkdir /opt/redis-2.4.14
    wget http://redis.googlecode.com/files/redis-2.4.14.tar.gz
    tar -xzf redis-2.4.14.tar.gz
    cd redis-2.4.14
    make

    cp -pf src/redis-benchmark /opt/redis-2.4.14/
    chown redis: /opt/redis-2.4.14/redis-benchmark
    cp -pf src/redis-check-dump /opt/redis-2.4.14/
    chown redis: /opt/redis-2.4.14/redis-check-dump
    cp -pf src/redis-cli /opt/redis-2.4.14/
    chown redis: /opt/redis-2.4.14/redis-cli
    cp -pf src/redis-sentinel /opt/redis-2.4.14/
    chown redis: /opt/redis-2.4.14/redis-sentinel
    cp -pf src/redis-server /opt/redis-2.4.14/
    chown redis: /opt/redis-2.4.14/redis-server
    mkdir /etc/redis
    mkdir /var/db/redis
    mkdir /var/log/redis
    mkdir /var/run/redis

Create config file */etc/redis/cozy.conf* with following content:

    bind 127.0.0.1
    dbfilename /var/db/redis/redis-cozy-dump.rdb
    logfile /var/log/redis/redis-cozy.log
    loglevel verbose
    port 6379
    save 900 1
    save 300 10


#### Daemon

Create supervisor configuration for CouchDB */etc/supervisor/conf.d/redis.conf* :

    [program:redis]
    autorestart=true
    command=/opt/redis-2.4.14/redis-server /etc/redis/cozy.conf
    directory=/var/run/redis
    redirect_stderr=true

Then run:
   
    supervisorctl update

### Install Postfix (mail sender)

    apt-get install postfix

### Install tools

    npm install cozy-monitor compound coffee-script

### Install Cozy Controller

    npm install cozy-controller

#### Daemon

Create supervisor configuration for Cozy Controller */etc/supervisor/conf.d/cozy-controller.conf* :

    [program:cozy-controller]
    autorestart=true
    command=NODE_ENV="production" cozy-controller -c -u --per 755
    redirect_stderr=true

Then run:
   
    supervisorctl update

### Install Cozy Data Indexer

    sudo mkdir /usr/local/var/cozy-indexer
    cd /usr/local/var/cozy-indexer
    git clone git://github.com/mycozycloud/cozy-data-indexer.git
    sudo pip install virtualenv
    cd /usr/local/var/cozy-indexer/cozy-data-indexer
    virtualenv virtualenv
    . virtualenv/activate/bin
    pip install --use-mirrors requirements/common.txt

#### Daemon

Create supervisor configuration for Cozy Indexer */etc/supervisor/conf.d/cozy-indexer.conf* :

    [program:cozy-indexer]
    autorestart=true
    command=/home/cozy/cozy-data-indexer/virtualenv/bin/python server.py
    directory=/home/cozy/cozy-data-indexer
    redirect_stderr=true
    user=cozy

Then run:
   
    supervisorctl update
### Install Cozy Data System, Home and Proxy

    cozy-monitor install data-system
    cozy-monitor install home
    cozy-monitor install proxy

### Install default apps

    cozy-monitor install notes
    cozy-monitor install toodos

### Install Nginx (enable HTTPS)

    sudo openssl genrsa -out ./server.key 1024
    sudo openssl req -new -x509 -days 3650 -key ./server.key -out ./server.crt
    sudo chmod 640 server.key
    sudo mv server.key /etc/cozy/server.key
    rsudo mv server.crt /etc/cozy/server.crt
    sudo chown cozy:ssl-cert /etc/cozy/server.key
    apt-get install nginx

Create this configuration file

    server {
        listen %(port)s;
        server_name %(server_name)s;

        ssl_certificate /etc/cozy/server.crt;
        ssl_certificate_key /etc/cozy/server.key;
        ssl_session_cache shared:SSL:10m;
        ssl_session_timeout 10m;
        ssl_protocols SSLv3 TLSv1;
        ssl_ciphers ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv3:+EXP;
        ssl_prefer_server_ciphers on;
        ssl on;

        gzip_vary on;

        location / {
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;
            proxy_redirect http:// https://;
            proxy_pass %(proxy_url)s;
        }

        access_log /var/log/nginx/%(server_name)s.log;
    }