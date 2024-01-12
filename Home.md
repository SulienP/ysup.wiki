# Y'SUP 
Bienvenue sur la documentation de **Y'Sup**. **Y'Sup** provient d'un Hackathon réalisé du 08/01/2024 au 12/01/2024. 
Ce projet a été réalisé par :
* Kévin Chaffaux => [NockIA](https://github.com/NockIA)(front/back)
* Steven Magaud => [steven04458](https://github.com/steven04458)(front)
* Dorian Martin => [dodolerian](https://github.com/dodolerian)(bdd)
* Sulien Payraudeau => [SulienP](https://github.com/SulienP) (back)
* Kylian Oger => Feature autre groupe \
Comme dit précédemment,le projet **Y'Sup** provient d'un Hackathon proposé par [Nantes Ynov Campus](https://www.ynov.com/campus/nantes). Le but du projet était *Ce qui nous manque sur l'extranet*. Nous devions donc ajouter ou améliorer un service de l'extranet.
***
Feature
***
Les features fait sur le projets sont:
Code pour un autre groupe (Kylian orger)
Correction d'orthographe
Photo avec le staff (Camille) 

***
#  Mais qu'est-ce que **Y'Sup**? 
***
\
Nous avons constaté, en tant qu'étudiant, que l'utilisation de mail pour pouvoir contacter les personnes de l'administration peut s'avérer compliqué. 
En effet, parfois, nous ne savions pas à qui nous adresser. Si ça devait être une personne de l'administration, de la pédagogie, de l'accueil . 
Nous avons alors réfléchi sur une solution de ticketing, c'est-à-dire, de proposer un système de ticket entre les élèves et les membres du staff. 
Le but étant de pouvoir créer un ticket, de lui ajouter une catégorie comme par exemple absences ou bien retard.
Le ticket sera alors remonté aux membres du staff concerné . \
Ainsi, les membres du staff pourront avoir accès aux tickets qui les concerne. 
Le staff pourrait également s'approprier le ticket, le mettant à différents états possibles, tel en cours ou bien traité. 
**Y'Sup** propose un système de priorité sur les tickets, qui est défini par le staff.

**Y'Supp** serait accessible depuis l'extranet et pourrait être déployé dans l'application. 

***
Comment lancer le projet
***
\
**Y'Sup** est basé sur plusieurs technologies :
- [JavaScript](https://developer.mozilla.org/fr/docs/Web/JavaScript) en langage principal avec [React](https://fr.legacy.reactjs.org/).
- [NodeJS](https://nodejs.org/en) est aussi utilisé.
- [HTML](https://developer.mozilla.org/fr/docs/Web/HTML)/[CSS](https://developer.mozilla.org/fr/docs/Web/CSS) pour le front.
- [SQLite](https://www.sqlite.org/index.html) pour la base de donnée .
- [Python](https://www.python.org/) pour l'insertion des données.\
Pour pouvoir lancer le projet :
1. Cloner le [git](https://github.com/SulienP/ysup)
2. Ouvrir 2 terminaux
3. Aller dans le dossier Front
4. Exécuter `` npm i `` dans le terminale
5. Exécuter `` npm run dev `` dans le terminale
6. Aller dans le dossier Back avec le deuxième terminal.
7. Exécuter `` npm i ``
8. Exécuter `` npm start ``  
9. Aller sur [http://localhost:5173/](http://localhost:5173/)  

***
# Partie technique 
***
Les objectifs du projet sont de créer un système de ticket entre staff et élève avec un tri efficace. Le tri se base sur plusieurs critères qui sont :
* L'importance du ticket :
L'importance des tickets a été définie par le staff.
Ainsi, pour l'équipe pédagogique, les tickets avec une plus grande importance seront les tickets liés au retour sur les intervenants.
Pour les responsables, directeurs et sous directrice, il est nécessaire qu'ils aient accès à tous les tickets afin d'avoir une vue d'ensemble. 
Pour les relations entreprises, l'importance des tickets se situe au niveau des retours pour alternance. 
Pour les retards, les retards dits longues durées sont à traité en premier.
Les mentors auront accès aux tickets concernant le matériel et les élèves.
* La catégorie du ticket :
Les tickets ont plusieurs catégories : Retard, absence, retour, intervenant, communication pédagogie ...
Les tickets sont accessibles en fonction du groupe auxquels appartiennent les différents utilisateurs. 
Certaines informations peuvent déjà être intégrées dans la base de donnée de Ynov. Si intégration de projet il y a, certaine fonctionnalité devront être adaptées.

L'organisation du projet se fait grâce à un trello https://trello.com/b/MThVUYPL/hackatons.  
Quand on intègre une nouvelle feature, il faut l'indiquer sur le trello et créer une branch correspondante sur le git.  
Toutes les branch du git doivent partir de dev et tout merge dans dev ou dans main nécessite un pull request.  

***
Configuration
***
**Y'Sup** est basé sur la technologie [NodeJs](https://nodejs.org/en). \
Le côté front lui utilise la technologie [ReactJs](https://fr.legacy.reactjs.org/). \
La version de NodeJS sur le projet est la v20.10.0. \
Le projet se divise en deux parties : le front et le back. \
Les requêtes sql sont faites avec du JavaScript et sont du SQLite. 
Ainsi que Python pour le seeder servant à générer les requêtes d'insertions pour la base de donnée. 

***
LOG
***
Voici les comptes admin de test:
log admin: FisherKaitlyn@gmail.com  
mdp : password  
log user : JimenezErin@gmail.com  
mdp : password  
***
# Fonctionnement concret du back
***
Le back fonctionne principalement grâce à deux fichiers :
back/controllers/Database-bis.js 
back/controllers/stuff.js

Le fichier Database-bis.js contient toutes les méthodes d'écriture/lecture/ouverture/fermeture de la base de donnée. 
Il y a également le système de gestion des permissions. 
Le fichier stuff.js contient lui toutes les méthodes asynchrones pour effectuer les requêtes sur la base de donnée.
Eine automatische Antwort erfolgt per E-Mail im Serviceordner.
Pour pouvoir ajouter une requête sql, il faudra le faire de la manière suivante.
Le fichier ```routes/stuff.js``` répertorie lui des routes afin d'accéder aux requêtes du back \

``
exports."inséré le nom" =  async(req, res) =>  {
 const group = await Database.Read(
        DBPATH,
        SQL_REQUEST,
        DATAS
}
``
\
En fonction de l'objectif de la requête, il faudra utiliser soit Database.Read pour tout ce qui ne modifiera pas la bdd et Database.Write pour tout ce qui concerne l'écriture, l'update ou modification de la bdd. 
Il faudra ensuite mettre la requête sql et les différentes variables.  
L'envoie de mail fonction grâce à [nodemailer](https://nodemailer.com/) et récupère des tokens OAuth2 .
Le mail est envoyé depuis une adresse mail créé exprès pour ça : ```ysupynov@gmail.com``
***
# Fonctionnement concret du front

Pour ce qui est du front concernant l'emplacement des fichiers important et leur fonctionnement il est nécéssaire de savoir : 
- Le dossier ```components``` répertories tous les composants 
- Le dossier ```config``` contient tous les fichier nécéssaire à la gestion des routes côté front, avec notamment la gestion de routes sécurisée nécéssitant un **jwt** valid pour y accéder  
- Dans le dossier ```services``` on y retrouve le service permettant de récupérer le cookie contant le ***jwt*** 
- Quant au dossier ```utils``` il contient les constants importante et global au projet côté front, comme l'adresse de l'api
***