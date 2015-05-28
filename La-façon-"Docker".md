**Note : cette page va progressivement être traduite en français. Si vous y changez des choses, merci de le signaler également sur la [page en anglais](https://github.com/cozy/cozy-setup/wiki/The-Docker-Way), afin qu'un membre de la communauté puisse répercuter le changement la-bas.**

Alors comme ça vous voulez utiliser Docker ?

Le but de cette page est de vous fournir un moyen clair et simple d'installer Cozy (de façon fiable et stable) sous Docker. Cependant, une connaissance superficielle de Docker est souhaitable. Pour cela, les étapes 0 à 4 de leur [tutoriel](https://www.docker.com/tryit/) est amplement suffisant.

# I - Introduction à Docker (les initiés peuvent sauter cette partie)
## 1 - Qu'est-ce que Docker ?

De façon très basique, Docker permet de faire tourner un logiciel dans un environnement isolé, sur un hôte linux, sans en manger toutes les ressources (la Virtualisation est beaucoup plus gourmande). Pour plus d'infos c'est par là : <https://www.docker.com/whatisdocker/>

## 2 - Pourquoi Docker ?

*Parceque c'est cool.*

Parceque vous voulez quelque chose de léger et que vous ne voulez pas casser votre Ubuntu en bidouillant Cozy.

## 3 - Pourquoi **pas** Docker ?

C'est un peu plus compliqué qu'une simple virtualisation (ex. Virtualbox), mais plus efficace.

Si votre materiel est vraiment limité, vous préfererez probablement passer par une installation basique, ou par une image (comme pour le Raspberry Pi).

# II - Allons-y ! (Installation)

Ici nous partirons du principe que vous avez déjà une distribution basée sur debian tournant sur votre système. De préférence Ubuntu 15.04 ou plus. Et que vous savez ouvrir un terminal. Sinon, vous devrez trouver un moyen d'installer docker dans votre distribution ou le faire [façon bourrin(https://docs.docker.com/installation/#installation).

`sudo apt-get install docker.io`

**n'oubliez surtout pas ".io" à la fin. Le packet "docker" n'est pas du tout ce qu'on recherche.**

Assurez-vous d'avoir la bonne version de Docker (>= 1.4) : 

`docker version` doit donc afficher "Client version: 1.4.0" ou plus. Si ce n'est pas le cas, la commande `docker exec`, que nous allons **beaucoup** utiliser ici ne marchera pas.

# III - Cozytons !

*Oui, déjà.*

## 1 - Installation

Vous *pourriez* utiliser une image pré-fabriquée, issue des dépôts Docker. C'est rapide, mais pas génial pour un usage personnel (notamment niveau sécurité). Nous utiliserons donc la jolie commande [ici présente](http://cozy.io/en/host/install.html#docker-image) :

`sudo docker build -t cozy/full github.com/cozy-labs/cozy-docker`

*Pause café n°1 : ça va prendre un bout de temps.*

## 2 - Lancez-le ! (pas trop fort).

Quand l'installation est terminée, vous pouvez démarrer le **container "moncozy"** via cette commande (*astuce : scriptez-la !*) : 

`sudo docker run --restart=always -d -p 80:80 -p 443:443 --name=moncozy --volume=/home/cozy/backup:/media/backup cozy/full`

*Oula ! Qu'est-ce que je fait ???*

Alors, vous démarrez un container nommé `--name=`moncozy, en tant que superutilisateur (`sudo`) docker, qui lance `run`, en tant que démon (`-d`), l'image `cozy/full` que vous venez de fabriquer.

*Oui mais -p, --restart=always et --volume ?*

`-p` redirige les ports utilisés par cozy vers l'hôte. Vous pouvez indiquer d'autres ports si ceux-ci sont déjà utilisés Par exemple: `-p 6500:443`. `--restart=always` demande à docker de tenter à tout prix de redémarrer le container s'il crash ou que l'hôte redémare.

`--volume` monte un répertoire de l'hôte DANS le container "moncozy". Ca aide pour les sauvegardes. Les répertoires correspondants sont créés automatiquement s'ils n'existent pas.

/!\ Le premier démarrage peux prendre longtemps (selon votre puissance de calcul) car Cozy crée un premier certificat SSL. Allez vous faire un autre cagé. Vous pouvez passer à l'étape suivante quand

`top`

ne montre plus "openssl" dans les premières lignes. (quittez avec "q").

*Est-ce que tout va bien ?*

Oui si une jolie page vous accueille sur <http://localhost/> (ou bien sur l'adresse de votre hôte).
Mais ne cozytez pas tout de suite. Vous voulez probablement préparer la **sauvegarde** et **les certificats auto-signés** d'abord.

## 3 - La config.

*Ici le peuple Docker voudra des Dockerfiles ou équivalent. Pour garder les choses simples et facilement configurable, nous n'en parlerons pas. Sauf si bien sûr quelqu'un veux rajouter un chapitre là-dessus.*

### a - Faire un joli certificat auto-signé.

Cette partie vous permettra d'avoir un vrai certificat auto-signé bien configuré, que vous pourrez importer sur vos appareils (ex. Android avec [CAdroid](https://play.google.com/store/apps/details?id=at.bitfire.cadroid&hl=fr)) ou votre navigateur web sans message d'erreur ou risque d'attaque type "l'homme au milieu".

Il y a pour cela cinq commandes à lancer. (*Astuce : scriptez-les !*)

`sudo docker exec moncozy openssl dhparam -out /etc/cozy/dh2048.pem -outform PEM -2 2048`

`sudo docker exec moncozy openssl genrsa -out /etc/cozy/server.key 2048`

*Attend attend, je fais qu...* vous démarrez openssl dans le container "moncozy" pour faire des trucs de cryptographie.

`sudo docker exec -it moncozy openssl req -new -x509 -days 3650 -key /etc/cozy/server.key -out /etc/cozy/server.crt`

*Euh, et `-it` c'est quoi ?*

Ca permet de répondre à quelques questions dans le terminal. Vous pouvez laisser tout vide **SAUF** `Common Name (e.g. server FQDN or YOUR name) []:` où vous **DEVEZ** mettre l'adresse web de votre hôte (ex : adresse.moncozy.com). Si vous laissez cette question sans réponse, il mettre "localhost" par défaut, et donc il sera impossible d'importer votre certificat sur votre appareil. Et votre navigateur vous affichera encore plus de mise en garde.

`sudo docker exec moncozy chmod 640 /etc/cozy/server.key`

`sudo docker exec moncozy supervisorctl restart nginx`


Enfin ! Votre serveur Nginx viens de redémarrer et utilise désormais le bon certificat !
Vous pouvez le vérifier en navigant vers l'adresse de votre hôte (qui peut être <https://localhost/> si vous ne travaillez sur un accès externe).

Firefox (ou autre) va alors vous montrer un message d'alerte. Cliquez "Détails techniques" pour vérifier. Le SEUL message d'erreur doit être "Le certificat n'est pas sûr car il est auto-signé." mais PAS "Ce certificat n'est valide que pour localhost". Si c'est le cas, [retour à la case départ](https://github.com/cozy/cozy-setup/wiki/The-Docker-Way#make-a-nice-auto-signed-certificate).


### b - Set backup.
On clean way to backup is to use the replication of your couchdb and backup the database file.

*Wait what ?*

\*Sigh\* we will see how to link the place cozy store all important data (the database) to another place (another database) **and** how to copy the file where the database put its data to put it wherever you want.

The name of the database is "couchdb". If you like, learn more [here](http://couchdb.apache.org/).

To talk to the database we'll use the `curl` command followed by a few stuff, and the Futon web interface.

#### - It Never Listen !
The couchdb daemon run IN the "moncozy" container, comfy there, but won't listen to us ! (it only listen to 127.0.0.1 by default).

Let's make it listen : 

`sudo docker exec sed -i "s/127.0.0.1/0.0.0.0/g" /etc/couchdb/default.ini`

`sudo docker exec supervisorctl restart couchdb`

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

#### - Make them talk

Navigate with your favorite browser on <http://[IP_of_moncozy]:5984/_utils/replicator.html>

You can log here (bottom right of the page) using moncozy's database login/pass, which you can find this way :
`sudo docker exec moncozy cat /etc/cozy/couchdb.login`

Once logged, select "local database" => Cozy, on the left part, and select "remote database" on the left and type : `http://[user_I_just_made]:[password_I_just_set]@[IP_of_couchdb]:5984/cozy`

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

Your containers are still here. They are just stopped. **Not** dead.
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