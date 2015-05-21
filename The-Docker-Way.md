So you want to install cozy the Docker way.

This page intend to give you a clear and easy walkthrought to a personnal and reliable cozy install, thought a superficial knowledge of Docker is advised : for that, just go trought the 0 to 4 steps of their tutorial, it should be enought to start <https://www.docker.com/tryit/>.

# I - Introduction (skip if you already know Docker well enough)
## 1 - What is Docker ?

In very simple term, it allows to run a software in an isolate environment on a linux system, without eating all your ressources (Virtualisation take more ressources). For a more precise description it's here <https://www.docker.com/whatisdocker/>

## 2 - Why Docker ?

*because it's cool*
When you want something light, and don't want to break your ubuntu installation when you mess up with your cozy install.

## 3 - Why not Docker ?

It's a bit harder to use than a basic virtualisation (like Virtualbox), thought more efficient.
If your hardware is really weak, you might want to do a basic install or an image install instead (like Raspberry Pi)

# II - Let's install docker !

Here we assume you already have a running debian-based system running on your computer, preferably Ubuntu 15.04 or better. And that you know how to open a terminal. If you don't, look in your distrib for a way to install Docker, or do it the [hard way](https://docs.docker.com/installation/#installation).

`sudo apt-get install docker.io`
*don't forget ".io" at the end, the "docker" package is something else*

Make sure your docker version is >= 1.4

`docker version`
should give you at least "Client version: 1.4.0" or better. Else the*
`docker exec`
command won't work which we'll heavily rely on.

# III - Let's Cozy !

*Yes, already.*
## 1 - Install

You *could* use a pre-packed image pulled from docker, but it's not really good for personnal or production usage. So let's use the nice command provided [here](http://cozy.io/en/host/install.html#docker-image) : 

`sudo docker build -t cozy/full github.com/cozy-labs/cozy-docker`

*here you go grab a coffee because it takes a while to complete*

## 2 - Launch it !

When the install is done, you can launch it via this command (*tip : script it !*) : 

`sudo docker run -d -p 80:80 -p 443:443 -p 5984:5984 --name=moncozy --volume=/home/cozy/backup:/media/backup cozy/full`

*Wait, what am I doing here ???*

Well, you start, as a superuser `sudo` docker, which `run`, as a deamon `-d`, the `cozy/full` image you just made.

*What about -p and --volume ?*

`-p` redirect cozy's port to your computer. You can indicate different ports if your port 80, 443, or 5984 are already in use. For example: `-p 6500:443`

`--volume` mount a directory from the host IN the cozy container. Helps with backup. The directory will be created if missing.

/!\ The first launch might take a while (openssl is creating a new certificate), so grab another cofee. You can go to the next part when

`top`

won't show you "openssl" on the first lines anymore. (quit with "q").

*Is everything ok ?*

Yes if you see a nice welcome page on <http://localhost/> (or on your host adress).
But don't start playing yet, you might want to prepare backup and auto-signed certificates first.

## 3 - The config part

*Here Docker people might want Dockerfiles or other stuff. To keep it simple, we won't. Unless you want to.*

### a - Make a nice auto-signed certificate

It will allow you to have a true certificate you can import on your devices or web browser to avoid error message and man-in-the-middle attacks.

There are six commands to run to do that. (*tip : script it !*)

`sudo docker exec moncozy openssl dhparam -out /etc/cozy/dh2048.pem -outform PEM -2 2048`

`sudo docker exec moncozy openssl genrsa -out /etc/cozy/server.key 2048`

*Wait, what am I...* You're starting openssl in the "moncozy" container to do crypto stuff.

`sudo docker exec -it moncozy openssl req -new -x509 -days 3650 -key /etc/cozy/server.key -out /etc/cozy/server.crt`

*Hey, what about `-it` ?*

It allows you to answer a few question, where you can (as you wish) leave everything blank.
**EXCEPT** "Common Name (e.g. server FQDN or YOUR name) []:" where you **MUST** put your host Domain Name Server, or IP. If you don't, you won't be able to use your certificate on your devices or web browser easily (if you leave it blank it default to localhost). 

`sudo docker exec moncozy chmod 640 /etc/cozy/server.key`

`sudo docker exec moncozy nginx stop`

`sudo docker exec moncozy nginx start`


Phew ! Your Nginx server just restarted and is now using the correct certificate !
You can check that browsing your host address (which might be <https://localhost/> if you are not working on a remote server). Firefox will shown you an alert, just click "technical details" to check that. It must show you an error message saying "Certificate is self-signed" but NOT "Certificate is only valid for localhost" only [try this again](https://github.com/cozy/cozy-setup/wiki/The-Docker-Way#make-a-nice-auto-signed-certificate).


### b - Set backup.
On clean way to backup is to use the replication of your couchdb and backup the database file.

*wait what ?*

\*Sigh\* we will see how to link the place cozy store all important data (the database) to another place (another database) **and** how to copy the file where the database put its data to put it wherever you want.

The name of the database is "couchdb". If you like, learn more here <http://couchdb.apache.org/>.

To talk to the database we'll use the `curl` command followed by a few stuff.

#### It Never Listen !
The couchdb daemon run IN the "moncozy" container. We already opened the ports [here](https://github.com/cozy/cozy-setup/wiki/The-Docker-Way#launch-it-) with the `-p` option.

But this lazy database won't listen to us ! (it only listen to 127.0.0.1 by default)
Let's make it listen : 

`sudo docker exec sed -i "s/127.0.0.1/0.0.0.0/g" /etc/couchdb/default.ini`

`sudo docker exec supervisorctl restart couchdb`

And try

`curl localhost:5984`

Success ! It gives you `{"couchdb":"Welcome"...`

*Yay ?*

More or less. This works, but is not really secure, as the database can be accessed (but not logged on) by any computer who can ping your host on 5984 port. \[Fix me ?\]. So make sure nobody from the outside world can access this port. Securing this kind of access goes beyond this wiki intends, though you can take a look on [couchdb doc](http://docs.couchdb.org/en/1.6.1/) to secure it via https or just [tunnel it through ssh](http://www.revsys.com/writings/quicktips/ssh-tunnel.html).

#### Set the other couchdb

We'll start here another container with another couchdb witch will listen to another port.
In this wiki we'll put it on the host as well, though you might want to put it on another remote computer (so if your hard drive burn you won't lose your data).

`sudo docker run -d -p 5985:5984 --volume=/home/cozy/backup:/media/backup --name=couchdb klaemo/couchdb`

It will automatically download, install then run this unofficial image with couchdb on it, listening to the 5985 port.
This container is well educated and already listen to the outer world (no need to edit the /etc/couchdb/default.ini file).

Secure it a bit by logging on http://localhost:5985/_utils/ and setting a user/password.

#### Make them talk

Navigate with your favorite browser on <http://localhost:5985/_utils/replicator.html>
- change localhost by your host address if necessary.
- Click "fix this" on the bottom right to fix the Admin party. Which is not secure. At All. Fix this. Now.


You can get moncozy's database login/pass with this command : 
`sudo docker exec moncozy cat /etc/cozy/couchdb.login`

Then log to <http://localhost:5984/_utils/replicator.html>, select "local database" => Cozy, on the left part, and select "remote database" on the left and type : http://\[user_I_just_made\]:\[password_I_just_set\]\moncozypassword\]@localhost:5985/cozy

If it works you should see something in "Event" if not after a few seconds, something's wrong...

# IV - Learn restart and reset.
[This wiki is under construction, please come back later to find the next parts]