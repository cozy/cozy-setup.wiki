## Hack

### 0. Get required tools

Read the "[[Setup a development environment|Setup Cozy Cloud Development environment]]" section before starting development. In a few words, developing a Cozy application requires CouchDB, Cozy Data System, Git, NodeJS, Coffeescript, Stylus and Brunch.

### 1. Get The template

With git, get the base application template we provide to you : 

    git clone https://github.com/mycozycloud/cozy-template

Rename folder :

    mv cozy-template my-app

And remove git configuration :

    cd my-app
    rm -rf .git

Or change it to your repository : 

    git remote rm origin
    git remote add orgin http://github.com/mynickname/myrepo.git

### 2. Install dependencies

Inside your app directory, run:

     npm install
     cd client
     npm install

### 3. Prepare modification

Client side requires a compilation after each modification. This painful operation can be executed automatically after each modification. For that just run following commands:

    cd client
    brunch w

This will start a daemon that rebuild your source every time a modification occurs, so it will block your terminal.

Then, start your application server:

    coffee server

### 4. Hack it !

That's all. Now you're ready to modify the code and make some new great web applications ! To understand better how to modify the template read our [[tutorial|https://github.com/mycozycloud/cozy-setup/wiki/Tutorial-:-the-bookmark-application]]

Database is already configured. To take advantage of Cozy Data system write your schema in the file db/schema.coffee then refer to the [[Cozy Adapter README|https://github.com/mycozycloud/jugglingdb-cozy-adapter/blob/master/README.md]].

#### Customize

Change *client/app/assets/icons/main_icon.png* and *client/app/assets/favicon.ico* to customize the icons of your app.

## Deploy

Make your app available through a public git repository and use the Cozy Home Application Manager to deploy your app and see the result.

If you want to test your app in a real production environment, we suggest you to build a vm with Vagrant and install the full Cozy stack on it. Then use the appmanager.coffee script to install/uninstall/update apps from the command line.

    # Setup
    wget https://raw.github.com/mycozycloud/cozy-setup/master/appmanager.coffee
    wget https://raw.github.com/mycozycloud/cozy-setup/master/package.json
    npm install

    # Run
    coffee appmanager install myapp https://github.com/myself/myapp.git --url https://mycozy/ --password allsecret
    coffee appmanager update myapp https://github.com/myself/myapp.git --url https://mycozy/ --password allsecret
    coffee appmanager uninstall myapp --url https://mycozy/ --password allsecret 

## Test

You should write tests before coding. Notably for the backend part. As test framework, we recommend [[Mocha|http://visionmedia.github.com/mocha/]]. Look at existing code for examples !