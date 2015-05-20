So you want to install cozy the Docker way.

This page intend to give you a clear and easy walktrought to a personnal and reliable cozy install, thought a superficial knowledge of Docker is advised : for that, just go trought the 0 to 4 steps of their tutorial, it should be enought to start <https://www.docker.com/tryit/>.

# introduction (skip if you already know Docker well enought)
## What is Docker ?

In very simple terms, it allows to run a software in an isolate environment on a linux system, without eating all your ressources (Virtualisation take more ressources). For a more precise description it's here <https://www.docker.com/whatisdocker/>

## Why Docker ?

*because it's cool*
When you want something light, and don't want to break your ubuntu installation when you mess up with your cozy install.

## Why not Docker ?

It's a bit harder to use than a basic virtualisation (like Virtualbox), thought more efficient.
If your hardware is really weak, you might want to do a basic install or an image install instead (like raspeberry Pi)

# Let's install docker !

Here we assume you already have a running debia-based system running on your computer, preferably Ubutun 15.04 or better. And that you know how to open a terminal. If you don't, look in your distrib for a way to install Docker, or do it the [hard way](https://docs.docker.com/installation/#installation).

`sudo apt-get install docker.io`
*don't forget ".io" at the end, the "docker" package is something else*

Make sure your docker version is >= 1.4

`docker version`
should give you at least "Client version: 1.4.0" or better. Else the*
`docker exec`
command won't work witch we'll heavyly rely apon.

# Let's Cozy !

*Yes, already.*
## Install

You *could* use a pre-packed image pulled from docker, but it's not really good for personnal or production usage. So let's use the nice command provided [here](http://cozy.io/en/host/install.html#docker-image) : 

`sudo docker build -t cozy/full github.com/cozy-labs/cozy-docker`

*here you go grab a coffee because it takes a while to complete*

## Launch it !

When the install is done, you can launch it via this command (tip : script it) : 

`sudo docker run -d -p 80:80 -p 443:443 -p 5984:5984 --name=moncozy --volume=/home/cozy/backup:/media/backup cozy/full`

*Wait, what am I doing here ???*

Well, you start, as a superuser `sudo` docker, witch `run`, as a deamon `-d`, the `cozy/full` image you just made.

*What about -p and --volume ?*

`-p` redirect cozy's port to your computer. You can indicate different ports if your port 80, 443, or 5984 are already in use. For example: `-p 6500:443`

`--volume` mount a directory from the host IN the cozy container. Helps with backup. The directory will be created if missing.

/!\ The first launch might take a while (openssl is creating a new certificate), so grab another cofee. You can go to the next part when

`top`

won't show you "openssl" on the firsts lines anymore. (quit with "q").

*Is everything ok ?*

Yes if you see a nice welcome page on <http://localhost/> (or on your host adress).
But don't start playing yet, you might want to prepare backup and auto-signed certificates first.

## The config part

*Here Docker people might want Dockerfiles or other stuff. To keep it simple, we won't. Unless you want to.*

### make a nice auto-signed certificate
It will allow you to have a true certificate you can import on your devices or web browser to avoid error message and man-in-the-middle attacks.
`sudo docker exec

[This wiki is under construction, please come back later to find the next parts]