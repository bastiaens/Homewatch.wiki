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

L’application comporte deux vues différentes:

Une vue console : permet de tapez des lignes de commandes pour recevoir plusieurs données sur les films stockées dans la base de données.

Une Gui (Graphical user interface) : permet au moyen de quelques clic de buttons de recevoir plusieurs données sur les films stockés dans la base de données. Et cela Présentées dans des tableaux de manière claire.

* L’utilisation de la vue console :

Un fois que l'application console lancé, un menu apparaît qui vous donne le choix de 5 options :

1. 1. Recherché un film
1. 1. Ajouter un film
1. 1. Mettre à jour un film
1. 1. Supprimer un film
1. 1. Quitter

Pour choisir une des options, il suffit de taper un des numéros.

__Recherché un film__

Cette option vous demande d’entrer un titre de film, puis renvoie tous les détails du film demander.


__Ajouter un film__

Cette option permet de rajouter un film à la base de données. Il vous sera demandé d’entrer plusieurs informations sur le film, comme le titre, …

__Mettre à jour un film__ (ne marche pas encore, en développement):

Cette option permet de modifier les données d’un film qui se trouve déjà dans la DB

__Supprimer un film__

Cette option permet de supprimer un film qui se trouve dans la DB. Il vous sera demandé d’entrer le titre du film que vous vouliez supprimer.

__Quitter__

Cette option permet de quitter l’application

* L’utilisation de la vue GUI :

Comme vous pouvez le voir, cette interface est composée de plusieurs partie :

* * Le textField du haut >> Sert à entrer un titre. 
* * Les bouttons >> Sert à manipuler l’interface.
* * Les textField plus bas >> Sert à entrer les données d’un nouveau film.
* * Le jTable >> Affiche-les ou le film en fonction de la demande.
* * La textArea en-dessous de la table >> Description du film.
* * La textArea du bas >> List des acteurs qui ont joués dans le film sélectionné.

* Comment ça marche…

__Récupérer tous les films:__

Un fois l'application lancé, appuyé sur le bouton afficheCatalogue.
Une fois cela fait, tous les films vont apparaître dans la table.

__Afficher la liste d’acteurs:__

Si vous désirez avoir une information supplémentaire sur un film sélectionné, comme par exemple les acteurs qui ont joués dans ce film.

__Sélectionnez un film:__

Cliquez sur le bouton Afficher acteurs.
La liste des acteurs correspondant au film sélectionné apparaît.

__Rechercher un film:__

Entrez le titre du film rechercher dans le champ texte du haut.
Cliquez sur le bouton Recherche.

__Ajouté un film :__

Entrez dans les champs texte à côté de la table les différents informations (titre, genre, …)
Cliquez sur le bouton nouveau.

__Supprimer un film __

Cliquez sur le bouton AfficheCatalogue pour avoir tous les films.
Entrez le titre du film que vous voulez supprimer dans le champ texte du haut.
Cliquez sur le bouton Supprimer.





