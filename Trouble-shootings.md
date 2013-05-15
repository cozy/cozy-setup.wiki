### Debian 7 (Wheezy)

The couchdb installation requires a specific version of spidermonkey. To use the right version with Debian 7, change the [line 169](https://github.com/mycozycloud/cozy-setup/blob/master/fabfile.py#L169) with: 

    'libmozjs185-dev',