To setup Cozy Cloud on a remote server, clone the cozy setup repository:

    apt-get install git
    git clone git://github.com/mycozycloud/cozy-setup.git
    cd cozy-setup

Then just refer to the [[README|https://github.com/mycozycloud/cozy-setup/blob/master/README.md]].

If you encounter any troubles while installing your Cozy Cloud, you can contact us through the [[issue page|https://github.com/mycozycloud/cozy-setup/issues]], ou mail contact@cozycloud.cc or via IRC on #cozycloud.

## All installation steps (for Debian/Ubuntu)

### Tools

Update your system packages to the latest versions :

    apt-get update
    apt-get upgrade

Install packages required for building, configuring and starting the Cozy stack:

    apt-get install python python-setuptools python-pip openssl
    apt-get install libssl-dev libxml2-dev libxslt1-dev build-essential git sudo

### Install Node.js

    wget http://nodejs.org/dist/v0.8.9/node-v0.8.9.tar.gz
    tar -xzf node-v0.8.9.tar.gz
    make
    make install
    rm -rf node-v0.8.9*



Work in progress...
