### Debian 7 (Wheezy)

The couchdb installation requires a specific version of spidermonkey. To use the right version with Debian 7, change the [line 169](https://github.com/mycozycloud/cozy-setup/blob/master/fabfile.py#L169) with: 

    'libmozjs185-dev',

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
