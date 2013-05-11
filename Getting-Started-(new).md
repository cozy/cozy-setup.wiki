## Your first application

### 0. Setup the development environment

First, you need to install required technologies: [[Node.js|http://nodejs.org/]], [[Coffeescript|http://coffeescript.org/#installation]] and [[Brunch|http://brunch.io/]].

We have created a CLI tool to ease your life when developing applications for CozyCloud: the [[Cozy Manager|https://github.com/mycozycloud/cozy-manager/]] ([[documentation|https://github.com/mycozycloud/cozy-manager/wiki]]). To install it, just run the following command:

```
npm install cozy -g
```
Then build the environment:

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
npm install -g compound brunch
cozy dev:init
cozy dev:start
cozy dev:vm-status
```
More informations about the CozyManager on [[its wiki|https://github.com/mycozycloud/cozy-manager/wiki]].

Now you should have a virtual machine up and running.
To get on how we made the Vagrant box for Cozy Cloud, please refer to [[ Package the Cozy Cloud development environment into a virtual machine ]] guide.

### 1. Initialize your project

You can use the Cozy manager to set up a new project:
```
cozy new my-new-awesome-project --github yourgithubname
```
This command will create the project skeleton and install the dependencies on your local system and create the associated git repository on github. Yes, you need a github account (for now, we hope to change that soon!) if you want to deploy the application into a CozyCloud instance.

### 2. Prepare for developments

Open two terminals:
* The first one will run the server:
```
cd my-new-awesome-project && coffee server.coffee
```
* The second one will run brunch:
```
cd my-new-awesome-project/client && brunch w
```
Client side requires a compilation after each modification. This painful operation can be executed automatically after each modification thanks to Brunch.

### 3. Hack it !

That's all. Now you are ready to do your first modifications and make some new great web applications ! Read our [[tutorial|https://github.com/mycozycloud/cozy-setup/wiki/Tutorial-:-the-bookmark-application]] for a better understanding the development of your first application.

Database is already configured. To take advantage of Cozy Data system write your schema in the file db/schema.coffee then refer to the [[Cozy Adapter README|https://github.com/mycozycloud/jugglingdb-cozy-adapter/blob/master/README.md]].

NB: We provide a little web UI to see the main logs of the Cozy Cloud daemons. Just connect to http://localhost:9099/ for this.

#### Customize

Change *client/app/assets/icons/main_icon.png* and *client/app/assets/favicon.ico* to customize the icons of your app.

## Deploy

Make your app available through a public github repository and use the Cozy Home Application Manager to deploy your app and see the result.

    cd myapp
    cozy deploy

## Test

You should write tests before coding. Notably for the backend part. As test framework, we recommend [[Mocha|http://visionmedia.github.com/mocha/]]. Look at existing code for examples !