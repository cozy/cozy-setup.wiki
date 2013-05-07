You don’t want to bother installing all the software needed on your computer but you still want to develop a web application for CozyCloud? Then you will a need virtual machine.

Have a look at [[Vagrant|http://vagrantup.com/]], it's an easy-to-learn tool to manage virtual machines. The following sections will explain how you can use Vagrant to start writing code in less than 5 minutes!

***

It is important to understand that the development environment is **NOT** a fully functional CozyCloud. It will settle for you everything you need to make applications but will skip the constraints you don't need (ie: authentification). Here are the required softwares:

* NodeJS and some modules (coffee-script, brunch, stylus, railway/compound)
* CouchDB (persistence management)
* Cozy Data System (persistence management)
* Cozy Data Indexer (indexation)
* Redis (data system event subscription)

## Getting ready in 5 minutes
* Download VirtualBox, a free and open-source software Vagrant uses to power virtual machines at [[https://www.virtualbox.org/wiki/Downloads]] and install it.
* Download the version 1.0.7 of Vagrant (a tool to easily manage VMs as a developer) at [[http://downloads.vagrantup.com/tags/v1.0.7]] and install it.

For ubuntu users, it's even simpler:
```
apt-get install virtualbox ruby gem
gem install vagrant
```
Open a terminal and create a folder to hold the virtual machine.
```
mkdir cozy-dev && cd cozy-dev
```

The [[CozyManager|https://github.com/mycozycloud/cozy-manager]] wraps virtual machine management so you don't have to bother with Vagrant:
```
npm install -g cozy
cozy dev:init
cozy dev:start
cozy dev:vm-status
```
More informations about the CozyManager on [[its wiki|https://github.com/mycozycloud/cozy-manager/wiki]].

Now you should have a virtual machine up and running. You can [[read our guide to get started|https://github.com/mycozycloud/cozy-setup/wiki/Getting-started]] and make awesome stuff for CozyCloud!

To get on how we made the Vagrant box for Cozy Cloud, please refer to [[ Package the Cozy Cloud development environment into a virtual machine ]] guide.