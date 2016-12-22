1. # EPHEC Projet Java 2016 - HomeWatch
___
## COMPOSITION DU GROUPE
- Olivier Bastiaens
- Jean Luc Muteba 
- Richard Van Brande

___
## OBJECTIF
Créer un programme qui fera office de gestionnaire de film. L’utilisateur aura à sa disposition plusieurs fonctionnalités qui lui permettront de Cataloguer, trier, coter ces films, ou rechercher une œuvre selon son titre, son genre, et ses acteurs.

___
## DESCRIPTIF DU CAHIER DES CHARGES
Ce programme Java de gestion de films gère un catalogue de films contenant chacun un descriptif (avec réalisateurs, acteurs principaux, année de sortie, scénario, studio, affiche et autres informations).

Ce programme dispose d’une fonction de recherche de films, de différents classements sur base du genre, des notes, l’ajout/retrait de films au catalogue,
Système de cotation à étoiles avec une partie commentaire.

Il serait entre autres possible d’aller récupérer diverses critiques de films venant des sites de critique les plus réputés comme Allociné ou Rotten Tomatoes, de pouvoir visionner leurs bande-annonce, voire de proposer les séances disponibles dans les cinémas les plus proches (si le temps nous le permet). Ces fonctionnalités seront basées sur la technologie du Socket.

___

## NOTRE DIAGRAMME UML DU PROJET JAVA: VIDEOTHEQUE:

![Diagramme uml videothèque](https://github.com/bastiaens/Homewatch/blob/master/Diagramme_UML_videoth%C3%A9que.jpg)
___

## NOTRE BASE DE DONNEE DU PROJET JAVA: VIDEOTHEQUE:

![ DB videothèque](https://github.com/bastiaens/Homewatch/blob/master/videot.jpg)
___

## MODE D'EMPLOI POUR INSTALLER ET UTILISER L'APPLICATION :

- installation de l'application:

_Base de données_

Tout d'abord télécharger le programme MySQL et Eclipse. Ensuite commencer par créer une base de données. Pour cela, lancer MySQL et connecter-vous à la base de données par défaut. Puis cliquez sur l’icône (SQL +), un onglet SQL File apparaîtra.
Télécharger le fichier texte (Videothque_script.txt) qui peut se trouve dans le dossier (data_base).
Copier le script dans l’onglet SQL File et exécuter le en appuyant sur l’icône éclaire.
Enfin faite la même chose mais avec le fichier Videothque_data.txt, pour avoir déjà quelques données dans votre base de données.

_Le code java :_

* Ouvrez Eclipse et commencer par créer un nouveau projet java. 
* Cliquez sur file > new>java project et suivez les étapes.
* Ensuite créer 3 package (Home.controleur, Home.modele, Home.vue) cliquez sur le dossier créer > clic droit sur scr >new       package et suivez les étapes.
* Téléchargez les différents fichiers qui se trouve dans le dossier Vue, modele, controleur
* Puis 

_Utiliser le fichier.jar :_

Ce fichier permet de faire la connexion entre votre DB et eclipse, c’est un pilote.

* Son Utilisation :

L’application comporte deux vues différentes :
Une vue console : permet de tapez des lignes de commandes pour recevoir plusieurs données sur les films stockées dans la base de données.
Une vue console : permet de tapez des lignes de commandes pour recevoir plusieurs données sur les films stockées dans la base de données.
Une Gui (Graphical user interface) : permet au moyen de quelques clic de buttons de recevoir plusieurs données sur les films stockés dans la base de données. Et cela Présentées dans des tableaux de manière claire.


