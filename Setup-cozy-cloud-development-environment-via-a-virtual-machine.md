You don’t want to bother installing all the software needed on your computer but you still want to develop a web application for CozyCloud? Then you will a need virtual machine.

Have a look at [[Vagrant|http://vagrantup.com/]], it's an easy-to-learn tool to manage virtual machines. The following part will explain how you can use Vagrant to start writing code in less than 5 minutes!

***

First, let's have a look at the environment composition.
It is important to understand that the development environment is **NOT** a fully functional CozyCloud. It will settle for you everything you need to make applications but will skip the constraints you don't need (ie: authentification). Here are the required softwares:

* NodeJS and some modules (coffee-script, brunch, stylus, railway/compound)
* CouchDB (for the persistence)
* Cozy Data System (for the persistence)
* Cozy Data Indexer (for the indexation)
* Redis (for the data system event subscription)

### Getting ready in 5 minutes
* Download VirtualBox, a free and open-source software Vagrant uses to power virtual machines at [[https://www.virtualbox.org/wiki/Downloads]] and install it.
* Download the latest version of Vagrant at [[http://downloads.vagrantup.com/]] and install it.

For ubuntu users, it's even simpler:
```
apt-get install virtualbox ruby gem
gem install vagrant
```
Open a terminal and create a folder to hold the virtual machine.
```
mkdir cozy-dev && cd cozy-dev
```
We are going to deploy a virtual machine here thanks to Vagrant. Keep the [[documentation|http://docs.vagrantup.com/v1/docs/getting-started/index.html]] with you while running the commands, it will help you if you are not used to Vagrant yet.
```
vagrant box add cozycloud-dev https://www.cozycloud.cc/media/cozycloud-dev-0.1.0.box
vagrant init cozycloud-dev
vagrant up
```
To ensure everything is working properly, please refer to the "Testing the virtual machine" section at the end of this page.

Now you should have a virtual machine up and running. You can [[read our guide to get started|https://github.com/mycozycloud/cozy-setup/wiki/Getting-started]] and make awesome stuff for CozyCloud!

### Packaging your own stack
This is how we set up the ready-to-dev base box for Vagrant. You can do it by yourself if you like.

###### 0.Install the dependencies
To run the installation on the virtual machine, you need to:
* Install [[Python|http://www.python.org/getit/]]
* Install [[Pip, a package manager for Python|http://www.pip-installer.org/en/latest/installing.html]]
* Fabric and Fabtools
```
sudo pip install fabric 
sudo pip install git+https://github.com/frankrousseau/fabtools.git
```

###### 1.Initialize the Vagrant instance
```
git clone https://github.com/mycozycloud/cozy-setup.git cozy-packaging
cd cozy-packaging
vagrant box add precise64 http://files.vagrantup.com/precise64.box 
vagrant init precise64
vagrant up
```

###### 2.Edit the configuration
Vagrant configuration is described in the Vagrantfile. Here is the [[Vagrantfile we recommend to use|https://github.com/mycozycloud/cozy-setup/blob/master/dev/Vagrantfile]].
For more information about Vagrantfile, [[read its documentation|http://docs.vagrantup.com/v1/docs/vagrantfile.html]].

###### 3.Install the software stack
```
# You will be asked for a password, use "vagrant"
fab -H vagrant@192.168.33.10 install_dev
```
The software stack is now installed.

###### 4. Updating CouchDB and Redis configuration
In order to be able to access CouchDB and Redis from your local system, you need to modify their configuration.

**CouchDB**
* edit the file: /usr/local/etc/couchdb/local.ini
* find the following line: "; bind_address = 127.0.0.1"
* replace it with: "bind_adress = 0.0.0.0"

**Redis**
* edit the file: /etc/redis/cozy.conf
* find the following line: "bind 127.0.0.1"
* replace it with: "bind 0.0.0.0"

The development environment has been installed. To check if everything is working properly, please refer to the "Testing the virtual machine" section at the end of this page.

###### 5.Packaging the box
Now you have built a virtual machine with everything you need in it, you can make it reusable thanks to Vagrant.
```
cd cozy-packaging/
vagrant package --vagrantfile Vagrantfile
```
Your base box should be in the working directory and named "package.box".

More information about Vagrant packaging [[here|http://docs.vagrantup.com/v1/docs/getting-started/packaging.html]].

## Testing the virtual machine
To check that everything is working properly, start the VM and open your browser.
The following URLs should all be accessible:
* [[http://localhost:9104]] (Cozy Home)
* [[http://localhost:9101]] (Data System)
* [[http://localhost:5984]] (Couchdb)
* [[http://localhost:6379]] (Redis, just check something's happening when you try to access this URL)

You can also use the CozyManager to perform those checks.
```
cozy dev:vm-status
```