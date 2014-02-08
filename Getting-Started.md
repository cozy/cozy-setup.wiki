**Warning**: This page is outdated. Please go to [cozy.io](http://cozy.io/hack/getting-started/) to read the most recent version.
*****************************************************************************************************


## Your first application

### 0. Setup the development environment

First, you need to install required technologies: 
* [[Node.js|http://nodejs.org/]]
* [[Coffeescript|http://coffeescript.org/#installation]]
* Ruby v1.9 or higher
```
npm install -g coffee-script
```
* [[Brunch|http://brunch.io/]] to manage compilations
```
npm install -g brunch
```
* Download VirtualBox, a free and open-source software Vagrant uses to power virtual machines at [[https://www.virtualbox.org/wiki/Downloads]] (NB: **get the 4.2.12 version since there is a bug between vagrant and virtualbox in the superior versions**) and install it.
Ubuntu users just run the following command:
```
apt-get install virtualbox
```
* Download the latest version of [[Vagrant|http://www.vagrantup.com/]] (a tool to easily manage VMs as a developer) at [[http://downloads.vagrantup.com/]] and install it (note: do **NOT** install from gem, as you need version 1.1 or over).
* cozy : We have created a CLI tool to ease your life when developing applications for CozyCloud: the [[Cozy Manager|https://github.com/mycozycloud/cozy-manager/]] ([[documentation|https://github.com/mycozycloud/cozy-manager/wiki]]). To install it, just run the following command:
```
npm install cozy -g
```

Then build the development environment:

Open a terminal and create a folder to hold the virtual machine.
```
mkdir cozy-dev && cd cozy-dev
```

The [[CozyManager|https://github.com/mycozycloud/cozy-manager]] wraps virtual machine management so you don't have to bother with Vagrant:
* Download and build the cozy development environmnet (about 15') 
```
cozy dev:init
```
* Launch it and check everything works.
```
cozy dev:start
cozy dev:vm-status
```
More informations about the CozyManager on [[its wiki|https://github.com/mycozycloud/cozy-manager/wiki]].

If you encounter a problem during the setup, please check the **Troubleshooting** section at the end of the page. If it doesn't help you, please report to us and we will do everything we can to help you.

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

That's all. Now you are ready to do your first modifications and make some new great web applications ! Read our [[tutorial|https://github.com/mycozycloud/cozy-setup/wiki/Tutorial-:-the-bookmark-application]] for a better understanding of your first application development.

Database is already configured. To take advantage of Cozy Data system write your schema in the file db/schema.coffee then refer to the [[Cozy Adapter README|https://github.com/mycozycloud/jugglingdb-cozy-adapter/blob/master/README.md]].

NB: We provide a little web UI to see the main logs of the Cozy Cloud daemons. Just connect to http://localhost:9099/ for this [deprecated 26/07/2013].

#### Customize

Change *client/app/assets/icons/main_icon.png* and *client/app/assets/favicon.ico* to customize the icons of your app.

## Deploy

Make your app available through a public github repository and use the Cozy Home Application Manager to deploy your app and see the result.

    cd myapp
    cozy deploy

## Test

You should write tests before coding. Notably for the backend part. As test framework, we recommend [[Mocha|http://visionmedia.github.com/mocha/]]. Look at existing code for examples !

## Troubleshooting
If you encounter a problem while installing the development environment, you might find the answer here.

### Error message at the end of the `cozy dev:start` command
Sometimes you might see errors under the "STARTING MAIN APPS" feedback. There is a good chance that everything is actually fine. 
* Wait 30 seconds and use the `cozy dev:vm-status` command to really know what's going on.
* If you still have issues, check `http://localhost:9104/`.
* If you don't see the cozy login page, please report to us we might have broken something.

### Being able to use SSH on Windows
Dear Windows user, you will have problems. The best solution is probably setting up a dual boot but if don't want to/can't we still have a solution.
In order to get it work, you must install git. Then add the `folderwhereyouinstalledit/bin` folder (the ssh.exe file must be inside!) to your path.