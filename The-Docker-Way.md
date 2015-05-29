**This page is hoped to mirror the french one. If you change something here, please notify it on [the french page](https://github.com/cozy/cozy-setup/wiki/La-fa%C3%A7on-%22Docker%22) so a french community member might translate it later**

So you want to install cozy the Docker way.

This page intend to give you a clear and easy walkthrought to a personnal and reliable cozy install, thought a superficial knowledge of Docker is advised : for that, just go trought the 0 to 4 steps of their tutorial, it should be enought to start <https://www.docker.com/tryit/>.

# I - Introduction (skip if you already know Docker well enough)
## 1 - What is Docker ?

In very simple term, it allows to run a software in an isolate environment on a linux system, without eating all your ressources (Virtualisation take more ressources). For a more precise description it's here <https://www.docker.com/whatisdocker/>

## 2 - Why Docker ?

*Because it's cool.*

When you want something light, and don't want to break your ubuntu installation when you mess up with your cozy install.

## 3 - Why not Docker ?

It's a bit harder to use than a basic virtualisation (like Virtualbox), thought more efficient.

If your hardware is really weak, you might want to do a basic install or an image install instead (like Raspberry Pi)

# II - Let's install docker !

Here we assume you already have a running debian-based system running on your computer, preferably Ubuntu 15.04 or better. And that you know how to open a terminal. If you don't, look in your distrib for a way to install Docker, or do it the [hard way](https://docs.docker.com/installation/#installation).

`sudo apt-get install docker.io`

**don't forget ".io" at the end, the "docker" package is something else**

Make sure your docker version is >= 1.4 : 

`docker version` should give you at least "Client version: 1.4.0" or better. Else the `docker exec` which we'll heavily rely on, won't work.

# III - Let's Cozy !

*Yes, already.*
## 1 - Install

You *could* use a pre-packed image pulled from docker, but it's not really good for personnal or production usage. So let's use the nice command provided [here](http://cozy.io/en/host/install.html#docker-image) : 

`sudo docker build -t cozy/full github.com/cozy-labs/cozy-docker`

*Here you go grab a coffee because it takes a while to complete.*

## 2 - Launch it !

When the install is done, you can launch it via this command (*tip : script it !*) : 

`sudo docker run --restart=always -d -p 80:80 -p 443:443 --name=moncozy --volume=/home/cozy/backup:/media/backup cozy/full`

*Wait, what am I doing here ???*

Well, you start a container `--name`d "moncozy", as a superuser (`sudo`) docker, which `run`, as a deamon (`-d`), the `cozy/full` image you just made.

*What about -p, --restart=always and --volume ?*

`-p` redirect cozy's port to your computer. You can indicate different ports if your port 80 or 443 are already in use. For example: `-p 6500:443`. `--restart=always` ask docker to always restart the container if it crash or if the host restart.

`--volume` mount a directory from the host IN the cozy container. Helps with backup. The directory will be created if missing.

/!\ The first launch might take a while (openssl is creating a new certificate), so grab another cofee. You can go to the next part when

`top`

won't show you "openssl" on the first lines anymore. (quit with "q").

*Is everything ok ?*

Yes if you see a nice welcome page on <http://localhost/> (or on your host adress).
But don't start playing yet, you might want to prepare **backup** and **auto-signed certificates** first.

## 3 - The config part

*Here Docker people might want Dockerfiles or other stuff. To keep it simple, we won't. Unless you want to.*

### a - Make a nice auto-signed certificate

It will allow you to have a true certificate you can import on your devices (ex. Android with [CAdroid](https://play.google.com/store/apps/details?id=at.bitfire.cadroid&hl=en) or web browser to avoid error message and man-in-the-middle attacks.

There are five commands to run to do that. (*tip : script it !*)

`sudo docker exec moncozy openssl dhparam -out /etc/cozy/dh2048.pem -outform PEM -2 2048`

`sudo docker exec moncozy openssl genrsa -out /etc/cozy/server.key 2048`

*Wait, what am I...* You're starting openssl in the "moncozy" container to do crypto stuff.

`sudo docker exec -it moncozy openssl req -new -x509 -days 3650 -key /etc/cozy/server.key -out /etc/cozy/server.crt`

*Hey, what about `-it` ?*

It allows you to answer a few question, where you can (as you wish) leave everything blank.
**EXCEPT** `Common Name (e.g. server FQDN or YOUR name) []:` where you **MUST** put your host Domain Name Server, or IP. If you don't, you won't be able to use your certificate on your devices or web browser easily (if you leave it blank it default to localhost). 

`sudo docker exec moncozy chmod 640 /etc/cozy/server.key`

`sudo docker exec moncozy supervisorctl restart nginx`


Phew ! Your Nginx server just restarted and is now using the correct certificate !
You can check that browsing your host address (which might be <https://localhost/> if you are not working on a remote server).

Firefox will shown you an alert, just click "technical details" to check that. It must show you an error message saying "Certificate is self-signed" only, but NOT "Certificate is only valid for localhost". If it does, [try this again](https://github.com/cozy/cozy-setup/wiki/The-Docker-Way#make-a-nice-auto-signed-certificate).


### b - Set backup.
On clean way to backup is to use the replication of your couchdb and backup the database file.

*Wait what ?*

\*Sigh\* we will see how to link the place cozy store all important data (the database) to another place (another database) **and** how to copy the file where the database put its data to put it wherever you want.

The name of the database is "couchdb". If you like, learn more [here](http://couchdb.apache.org/).

To talk to the database we'll use the `curl` command followed by a few stuff, and the Futon web interface.

#### - It Never Listen !
The couchdb daemon run IN the "moncozy" container, comfy there, but won't listen to us ! (it only listen to 127.0.0.1 by default).

Let's make it listen : 

`sudo docker exec moncozy sed -i "s/127.0.0.1/0.0.0.0/g" /etc/couchdb/default.ini`

`sudo docker exec moncozy supervisorctl restart couchdb`

Now let's find the ip of your container : 

`docker inspect moncozy | grep IPAddress`

And see if couchdb works

`curl [ipofmoncozy]:5984`

Success ! It gives you `{"couchdb":"Welcome"...`

*Yay ?*

Yup. On an open access couchdb putting 0.0.0.0 like we did up there is bad. Thought in a docker, it can only be accessed from the host, so it's ok. Just secure your host.

#### - Set the other couchdb

We'll start here another couchdb in a docker container.
In this wiki we'll put it on the same host, though you might want to work something to put your backup couchdb  on another remote computer (so if your hard drive burn you won't lose your data).

`sudo docker run -d --volume=/home/cozy/backup:/media/backup --name=couchdb klaemo/couchdb`

It will automatically download, install then run this **unofficial image** with couchdb on it.
This container is well educated and already listen to the host (no need to edit the /etc/couchdb/default.ini file this time).

This again : `docker inspect couchdb | grep IPAddress`

Secure it a bit by logging on <http://[IP_of_couchdb]:5985/_utils/> and setting a user/password.

Then "create a new database" named cozy. It will soon be in use.

#### - Make them talk

Navigate with your favorite browser on <http://[IP_of_moncozy]:5984/_utils/replicator.html>

You can log here (bottom right of the page) using moncozy's database login/pass, which you can find this way :
`sudo docker exec moncozy cat /etc/cozy/couchdb.login`

Once logged, select "local database" => Cozy, on the left part, and select "remote database" on the right and type : `http://[user_I_just_made]:[password_I_just_set]@[IP_of_couchdb]:5984/cozy`

*Tip : make it "continuous" if you want a perfect real-time mirroring !*

If it works you should see something in "Event". If not after a few seconds, something is wrong. Find debugging data here :  

`sudo docker exec moncozy tail -n 50 /var/log/couchdb/couch.log`

Also do it for couchdb if needs be.

#### - backup and restore the database file

Here we'll backup the database file, but only the one from couchdb.

Why ? Because it's easier to backup and restore when you control the password. (each time you re-create the cozy container from scratch, the password change, which can be messy when restoring the `cozy.couch` file).

So let's backup : 

`docker exec moncozy cp -a /var/lib/couchdb/cozy.couch /media/backup/cozy.couch`

So here we copy, archive-mode `-a` the `cozy.couch` file, and put it in the **host** directory `/home/cozy/backup`

*Whaaaaat ? I don't see this path in the command you gave me !*

Yup. We're working IN the container, here. And when we started the moncozy container, we asked him to mount the host directory `/home/cozy/backup` on the `/media/backup` path.

So after that command, you'll find your `cozy.couch` database in `/home/cozy/backup`. If you want to set another path, do it when you start the container, [here](https://github.com/cozy/cozy-setup/wiki/The-Docker-Way#2---launch-it-).

Restore it : 
`docker exec moncozy cp -a /media/backup/cozy.couch /var/lib/couchdb/cozy.couch`

Here we are :-) You might have to restore the replication, or restart the `couchdb` after that. [testing needed]

# IV - Learn restart and reset.

## 1 - Restart

*Hey, I had to reboot, and my server is down, do I run the "run" command again ?*

NO.

Your containers are still here. And they should have restarted as well if you used the `--restart` option. If not, they are just stopped. **Not** dead.
So just restart them :
 
`docker start moncozy couchdb`

And everything should be back.

## 2 - Reset

*Hey, I want to start from scratch again, do I run the "run" command again ?*

**NO**. Uh... yes. Uh... a bit of both ?

First you have to clean your old containers.
List them : 

`docker ps`

If you have not mess up too much, there should only be "moncozy" and "couchdb"
Remove them AND their filesystem (with `-v`), or their ghost filesystem will haunt your hardrive forever. Almost. At least take a lot of place until you dig in docker's filesystems.

`docker rm -v moncozy couchdb`

## 3 - restore

*Hem, I want to restart from scratch but include my old database. What do I do ?*

You do everything again.
If you made a few scripts on the way it's really fast and easy.
To restore don't forget to [restore](https://github.com/cozy/cozy-setup/wiki/The-Docker-Way#--backup-and-restore-the-database-file) the file => couchdb THEN make the replication process