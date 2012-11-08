## Hack

### 0. Get tools and start servers

Read the "[[Setup a development environment|Setup Cozy Cloud Development environment]]" section before starting development. In a few words, developing a Cozy application requires CouchDB, Cozy Data System, Git, NodeJS, Coffeescript, Stylus and Brunch.

We recommend you to deploy the cozy stack in a virtual machine to not mess up your computer. If you use that do not forget to update the adapter configuration of your application. More infos [[here|https://github.com/mycozycloud/jugglingdb-cozy-adapter]].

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


### 2. Prepare modification

Client side requires a compilation after a modification. This painful operation can be executed automatically after each modification. For that just run following commands:

    cd client
    brunch w

Start your application server:

    coffee server

### 3. Hack it !

That's all. Now you're ready to modify the code and make some new great web applications ! To understand better how to modify the template read our [[tutorial|https://github.com/mycozycloud/cozy-setup/wiki/Tutorial-:-the-bookmark-application]]

Database is already configured. To take advantage of Cozy Data system write your schema in the file db/schema.coffee then refer to the [[Cozy Adapter README|https://github.com/mycozycloud/jugglingdb-cozy-adapter/blob/master/README.md]].

## Deploy

Make your app available through a public git repository and use the Cozy Home Application Manager to deploy your app and see the result.

If you want to test your app in a real production environment, we suggest you to build a vm with Vagrant and install the full Cozy stack on it. Then use the appmanager.coffee script to install/uninstall/update apps from the command line.

    coffee appmanager install myapp https://github.com/myself/myapp.git --url https://mycozy/ --password allsecret
    coffee appmanager update myapp https://github.com/myself/myapp.git --url https://mycozy/ --password allsecret
    coffee appmanager uninstall myapp --url https://mycozy/ --password allsecret 

## Tests

We recommend that you write tests before coding. Notably for the backend part. As test framework, we recommend [[Mocha|http://visionmedia.github.com/mocha/]]. Look at existing for examples !