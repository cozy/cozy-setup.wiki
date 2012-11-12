NB: This installation is only suited for debian like system.


### Debian/Ubuntu instructions

To setup Cozy Cloud Development, install Fabric:

    sudo apt-get install python python-pip python-dev
    sudo pip install fabric fabtools

Download the script file:

    wget https://raw.github.com/mycozycloud/cozy-setup/master/dev/fabfile.py

And in the same directory run Installation script:

    fab install_dev # or fab install_light_dev or install_medium_dev

Now you are ready for the [[Getting Started Guide|https://github.com/mycozycloud/cozy-setup/wiki/Getting-started]] !


### Development Environment composition

#### light installation 
* NodeJS and modules (coffee-script, brunch, stylus, railway)

#### medium installation
(add persistence) 

* NodeJS and modules (coffee-script, brunch, stylus, railway)
* CouchDB
* Cozy Data System

#### full installation
(add caching, indexation and data system event subscription)

* Redis
* CouchDB
* Cozy Data System
* Cozy Data Indexer
* NodeJS and modules (coffee-script, brunch, stylus, railway)


#### About virtual machines

If you do not want to add too much software on your computer, we recommend you to deploy the cozy stack in a virtual machine. Have a look at [[Vagrant|http://vagrantup.com/]], it's an easy-to-learn tool to manage virtual machines.

If you use a VM, do not forget to update the adapter configuration of your application. More infos [[here|https://github.com/mycozycloud/jugglingdb-cozy-adapter]].
