### I can only install one application

When you try to install an application it is marked as broken and it has the same behaviour for every additional applications. 

Check the amount of RAM available on your system by clicking on the manage button on your home page. If you RAM machine is full, that means your Cozy can't install new applications.

### Install never ends until I refresh the page (F5)

That's because the data-system module is not properly synchronized with the database. Just restart the data system and everything should be back to normal.

    # On the cozy host
    sudo cozy-monitor restart data-system

### Nginx and Debian

Actually Nginx is installed through an Ubuntu PPA. Previously, Debian packaged were provided, that's no more the case. So you need to install it manually and set the redirection yourself. We'll provide soon more informations about this issue.

Add this to your apt sources

    deb http://nginx.org/packages/debian/ squeeze nginx
    deb-src http://nginx.org/packages/debian/ squeeze nginx

Add this signing key

    curl http://nginx.org/packages/keys/nginx_signing.key | sudo apt-key add -

### CouchDB and Debian 6 (Squeeze)

The couchdb installation requires a specific version of spidermonkey. To use the right version with Debian 6, change the [line 169](https://github.com/mycozycloud/cozy-setup/blob/master/fabfile.py#L169) with: 

    'libmozjs-dev',

### CouchDB password

If you run several time the installation, the db password and the password used by the data-system could become different. To reset the password, comment the last line of `/usr/local/etc/couch/local.ini` in the admin section. Delete the file `/etc/cozy/couchdb.login` Then run installation again or run this command:

    fab config_couchdb

### Process duplication

Sometimes a Node.js process duplication occurs. In that case, the simplest way to go back to normal is to run the following commands:

    sudo supervisorctl stop cozy-controller
    sudo pkill -9 node
    sudo supervisorctl start cozy-controller

### Server error occured on login

Check that your home is installed. In your browser go to _https://yourcozyurl/status_
Check that everything is set to true. If Home is marked as false, that means it is not running. To solve this problem type the following commands in a terminal of your remote server:

    cozy-monitor uninstall home
    cozy-monitor install home

### Raspberry installation and Node.js (ARM processors)

 Node.js require a specific configuration to be built on an ARM processor. So to make it work a specific package is required ([source](http://oskarhane.com/raspberry-pi-install-node-js-and-npm/)). Run the following command on the target server:

    #!/bin/bash
 
    # Make a new dir where you'll put the binary
    sudo mkdir /opt/node
 
    # Get it
    wget http://nodejs.org/dist/v0.8.17/node-v0.8.17-linux-arm-pi.tar.gz
 
    # unpack
    tar xvzf node-v0.8.17-linux-arm-pi.tar.gz
 
    # Copy to the dir you made as the first step
    sudo cp -r node-v0.8.17-linux-arm-pi/* /opt/node
 
    #Add node to your path so you can call it with just "node"
    cd ~
    nano .bash_profile
 
    # Make symbolic links
    ln -s /opt/node/bin/node  /usr/bin/node
    ln -s /opt/node/bin/npm  /usr/bin/npm
    
    #Test
    node -v
    npm -v
 
Then modify the fabfile downloaded to insall cozy by commenting [this line](https://github.com/mycozycloud/cozy-setup/blob/master/fabfile.py#L59).

After that that you can try again running the Cozy installation with this command (user is your root/sudoer and ip is the IP address of your raspberry) :

    fab -H user@ip install 

Redis require additional commands:

    sudo mkdir /var/run/redis
    chown redis:redis /var/run/redis/
    supervisorctl start redis_cozy

### Cozy Controller not started

If you get ECONNRESET when installing apps using the cozy-monitor, check if the cozy-controller is correctly started
   
    sudo supervisorctl

and check if the cozy-monitor is using port 9002

    $sudo netstat -plunt | grep 9002
    tcp        0      0 0.0.0.0:9002            0.0.0.0:*               LISTEN      997/node


