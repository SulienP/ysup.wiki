# Y'SUP 
Bienvenue sur la documentation de **Y'Sup**. **Y'Sup** provient d'un Hackathon réalisé du 08/01/2024 au 12/01/2024. 
Ce projet a été réalisé par :
* Kévin
* Steven
* Dorian
* Sulien
Comme dit précédemment,le projet **Y'Sup** provient d'un Hackathon proposé par [Nantes Ynov Campus](https://www.ynov.com/campus/nantes). Le but du projet était *Ce qui nous manque sur l'extranet*. Nous devions donc ajouter ou améliorer un service de l'extranet.

***

# Mais qu'est-ce que **Y'Sup**? 

***
Nous avons constaté, en tant qu'étudiant, que l'utilisation de mail pour pouvoir contacter les personnes de l'administration peut s'avérer compliqué. 
En effet, parfois, nous ne savions pas à qui nous adresser. Si ça devait être une personne de l'administration, de la pédagogie, de l'accueil . 
Nous avons alors réfléchi sur une solution de ticketing, c'est-à-dire, de proposer un système de ticket entre les élèves et les membres du staff. 
Le but étant de pouvoir créer un ticket, de lui ajouter une catégorie comme par exemple absences ou bien retard.
Le ticket sera alors remonté aux membres du staff concerné .
Ainsi, les membres du staff pourront avoir accès aux tickets qui les concernes. 
Le staff pourrait également s'approprier le ticket, le mettant à différents états possibles, tel en cours ou bien traité. 
**Y'Sup** propose un système de priorité sur les tickets, qui est défini par le staff.
***
Comment lancer le projet
***
**Y'Sup** est basé sur plusieurs technologies :
- JavaScript en langage principal
- HTML/CSS pour le front
- SQLite pour la base de donée
Pour pouvoir lancer le projet :
1. Cloner le [git](https://github.com/SulienP/ysup)
2. Ouvrir 2 terminaux
3. Aller dans le dossier Front
4. Exécuter `` npm run dev ``
5. Aller dans le dossier Back avec le deuxième terminal.
6. Exécuter `` nmm start ``  
7. Aller sur [http://localhost:5173/](http://localhost:5173/)

***
# **Partie technique **
***
**Y'Sup** est basé sur la technologie NodeJs. 
Le backend et les requêtes SQL sont réalisée en JavaScript sous forme de promesse.