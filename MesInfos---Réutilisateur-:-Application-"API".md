# Préparation
Vous devez dans un premier installer l'environnement de développement Cozy. Le processus est détaillé sur la page [Getting Started](https://github.com/mycozycloud/cozy-setup/wiki/Getting-Started).

Ensuite, suivez les opérations suivantes pour obtenir un squelette d'application prêt à l'emploi :
```
cd cozy-dev # le dossier cozy-dev est celui dans lequel vous avez créé la machine virtuelle lors du "getting started" 
git clone https://github.com/jsilvestre/cozy-template-api.git cozy-votrenom
cd cozy-votrenom/
rm -rf .git/
git init
git commit -am "Initial commit"
npm install
```

**Mise en place du jeu de données de test. @TODO: n'est pas prêt à ce jour !**

Le jeu de données de test, qu'on appellera "fixtures" prend la forme d'un script à exécuter quand vous souhaitez purger/remplir la base de données.
Pour l'utiliser, rien de plus simple :
```cofffescript
coffee fixtures.coffee
```
@TODO : adapter le script existant avec les doctypes et données MesInfos et l'ajouter dans le dépôt de l'app "template-api"

# Développement de votre application
Afin de rendre le développement le plus simple possible, nous avons réduit au maximum les modifications que vous devrez effectuer. Elles se concentrent sur deux parties :
* Le serveur, par le biais du fichier ["api-manager"](https://github.com/jsilvestre/cozy-template-api/blob/master/server/lib/api-manager.coffee)
* Le client qui vous permettra d'intégrer votre charte graphique, via le fichier ["index.ejs"](https://github.com/jsilvestre/cozy-template-api/tree/master/client)

## Configuration
Il s'agit tout d'abord de configurer l'application pour la "personnaliser".
* Définissez tout d'abord un identifiant personnel en changeant [la valeur de l'attribut "reutilisateurID"](https://github.com/jsilvestre/cozy-template-api/blob/master/server/lib/api-manager.coffee#L11).
Assurez-vous que cet identifiant est unique auprès de la FING et qu'il ne comporte aucun caractère "exotique" (que des lettres, donc).
Cet identifiant sera utilisé pour la création (automatique) d'un doctype particulier qui stockera la configuration de votre application (c'est-à-dire les identifiants de l'utilisateur de façon sécurisée).
* Précisez ensuite l'adresse de votre API en changeant [la valeur de l'attribut "apiHostname"](https://github.com/jsilvestre/cozy-template-api/blob/master/server/lib/api-manager.coffee#L7).

C'est tout !

## Requêter votre API
La partie "requêtage" de votre API est dans deux parties : 
* vous devez d'abord "écouter" le Data System (qui est une surcouche à CouchDB) pour récupérer les données qui vous intéressent
* vous devez ensuite définir un traitement à effectuer sur ces données (dans la plupart des cas, l'envoi à votre API).

### Déclaration des événements à écouter
La partie "écoute" se réalise via l'attribut ["events"](https://github.com/jsilvestre/cozy-template-api/blob/master/server/lib/api-manager.coffee#L14). Vous déclarez une suite d'élément de la forme suivante :

"{nomDuDoctype}.{typeDEvénement}": "{callback}"

* {nomDuDoctype} est le nom du doctype qui vous intéresse (par exemple : notes, alarm, ...)
* {typeDEvénement} une valeur parmi : create, update, delete. Indiquez "*" pour capter tous les événements
* {callback} une fonction à définir à la suite du constructeur

Inspirez-vous des exemples par défaut pour vous aider à mieux comprendre (et pour réutiliser la syntaxe !).

### Traitements des événements déclenchés
La partie "traitement" se réalise via la définition de méthode de la classe ApiManager.
Voyez [un exemple simple](https://github.com/jsilvestre/cozy-template-api/blob/master/server/lib/api-manager.coffee#L43-L51).
Lorsqu'un document du doctype "user" est modifié, la fonction "onInterUpdate" est appelée. Cette dernière utilise un client HTTP (@api) pour exécuter un GET test/ sur le serveur "apiHostname".

Le client HTTP (@api) est disponible dans toutes les fonctions et vous permettra de réaliser les appels à votre API. La documentation complète du module utilisée se trouve [ici](https://github.com/mycozycloud/request-json#how-it-works).

Détaillons à présent les arguments des "callbacks" déclarés : (event, id, err, doc)
* event : le type d'événement qui a déclenché l'appel de la fonction
* id : l'ID dans la base de données du document concerné par l'événement
* err : s'il y a eu une erreur, c'est à vous de la traiter ([exemple de traitement d'une erreur, l'affichage simple](https://github.com/jsilvestre/cozy-template-api/blob/master/server/lib/api-manager.coffee#L46-L47))
* doc : le dernier paramètre contient le document s'il existe (dans le cas d'un delete, il n'existe pas) au format JSON

### Questions récurrentes
**Comment l'authentification à mon API est-elle gérée ?**

L'authentification est gérée par le code du template de base, vous n'avez pas à le modifier si vous souhaitez garder ce fonctionnement. Il s'agit d'une authentification basique ([voir Wikipédia](http://fr.wikipedia.org/wiki/HTTP_Authentification#M.C3.A9thode_Basic)). Les identifiants (qui sont aussi sur votre plateforme) sont stockés automagiquement lorsque l'utilisateur les entre via l'interface du client (nous détaillons ce point plus loin).

**Comment récupérer les documents à l'initialisation ?**

Il existe un moyen très simple : écouter l'événement "reutilisateurnameconfig.update" dans l'api-manager qui est déclenché lorsque l'utilisateur entre ses identifiants dans le client.
Dans le "callback", vous pouvez alors déclencher des requêtes sur le Data System à votre guise pour envoyer les données sur votre plateforme.
La partie doctype de l'événement ("reutilisateurnameconfig") est composée de la valeur de l'attribut que vous avez précisée plus haut (attribut "reutilisateurID") suffixée de "config".

Un exemple se trouve dans [le code par défaut](https://github.com/jsilvestre/cozy-template-api/blob/master/server/lib/api-manager.coffee#L29-L41) de l'api-manager.

**Comment manipuler le Data System pour obtenir les données qui m'intéressent ?**

Vous devez pour cela effectuer une requête POST sur le Data System comme le montre [l'exemple](https://github.com/jsilvestre/cozy-template-api/blob/master/server/lib/api-manager.coffee#L29-L41).
Le point de documentation qui vous intéresse se trouve [ici](https://github.com/mycozycloud/cozy-data-system/wiki/Api#api-request). Les "requêtes" du Data System sont en fait un map-reduce (concept des bases de données NoSQL) qui permet de générer une vue CouchDB (vous ne devriez pas avoir besoin de connaître ces concepts en détails néanmoins nous vous donnons les mot-clés à titre informatif).

Ce qui vous intéresse se trouve à la première ligne : POST request/:type/:req_name/ :
* :type est le nom du doctype que vous souhaitez requêter
* :req_name est le nom de la requête

En principe, une requête "all" existe et permet de récupérer tous les documents d'un doctype donné. Vous ne devriez avoir besoin que de ce dernier.

## Intégration de l'interface du client
Le client prend la forme d'une simple page HTML mais vous pouvez le modifier à votre guise !
Nous vous conseillons vivement d'intégrer votre charte graphique. Gardez cependant la logique du formulaire intacte puisqu'il permettra aux utilisateurs de renseigner leurs identifiants.
Vous pouvez placer vos ressources (images, feuilles de styles, javascript) dans le dossier "public".

# Packagez votre application
Avant de pouvoir tester votre application dans un Cozy en mode "production" vous devez déclarer à quels doctypes vous souhaitez accéder et pourquoi.
Pour cela modifiez le fichier [package.json](https://github.com/jsilvestre/cozy-template-api/blob/master/package.json) en suivant la documentation déjà écrite à ce sujet (https://github.com/mycozycloud/cozy-setup/wiki/The-application%27s-manifest).

# Testez votre application
Un moyen simple de tester votre application est d'exécuter le script de "fixtures" une fois votre application lancée (pour passer sur tous les événements "create") et de ré-enregistrer les identifiants "clients" (pour déclencher le "callback" de l'ajout initial).

# Déployez votre application
@TODO : se mettre d'accord sur les modalités de déploiement