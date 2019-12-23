# BACKLOG : Sprint 2

Pour ce deuxième sprint, on se propose d'abord d'améliorer le système de monstres. On voudrait que le personnage puisse attaquer les monstres présents sur le plateau, on voudrait aussi ajouter un système résurrection du personnage (on a la droit à trois essais pour rejoindre la case de fin avant de faire _game over_). On voudrait en outre ajouter des cases spécifiques, en particulier, on voudrait introduire une case de téléportation ainsi qu'une case de boue qui ralentirait le joueur. 

En outre, on voudrait aussi mettre en place une interface graphique utilisateur (GUI) qui permette d'afficher le temps écoulé depuis le début du jeu, le nombre de monstres battus ainsi que le nombre de résurrections restantes pour le personnage. 

## SPRINT 1 - Héritage des objectifs non-atteints

1. Il ne se passe actuellement rien lorsque monstre et joueur se rencontrent;
2. Les monstres sont sont pas actuellement capables de se déplacer;

## SPRINT 2
On définit ci-après, par ordre de priorité les caractéristiques à mettre en place.

1. Attaquer les monstres
2. Système de résurrection
3. Case de téléportation
4. Case de boue
5. GUI


## Diagramme de classes
__Faire clic-droit ouvrir dans un nouvel onglet pour avoir un aperçu plus détaillé !__
![ClassesSprint2](https://github.com/Sutcenes/EzMazeWikiSource/blob/master/Images_WIKI/ClassesSprint2.png)

## Diagramme de Séquence : Mouvement du personnage
__Faire clic-droit ouvrir dans un nouvel onglet pour avoir un aperçu plus détaillé !__
![SequenceSprint2](https://github.com/Sutcenes/EzMazeWikiSource/blob/master/Images_WIKI/SequenceSprint2MvtJoueur.png)

### GUI
On ajoute :
Une inner-class _policeEcriture_ à la class Assets. Et on définit 3 typographies (petit, moyen, gros). Pour utiliser ce nouvel Asset, On ajoute un attribut _OrthographicCamera cameraEcriture_ dans notre WorldRenderer. On y associe autant de méthodes que nécessaire : une méthode pour l'affichage de chaque élément.

1. _renderNbResu()_
2. _renderTime()_
3. _renderNbMonstresTues()_

On compilera toutes ces méthodes dans une méthode _renderInterfaceGraphiqueUtilisateur()_. Celle-ci sera appelée dans la méthode _render()_ de la même classe _WorldRenderer_.

### Attaque Joueur
On ajoute une énumération d'état comme _attaque_ et _paisible_ dans la classe _Personnage_. Ces énumérations nous permettrons de connaître l'état du joueur. L'action d'attaquer sera traitée pour elle même, comme le déplacement, dans le _WorldController_. 

### Systeme de résurection
On dira que lorsque le joueur meurt (pour l'instant il s'agit d'une simple collision avec un monstre), il est renvoyé au départ du labyrinthe et perd une vie. Il ne s'agit pas d'un système de points de vie (puisque le joueur meurt) mais bien d'un système de résurrection : on repart du départ. 

1. Le nombre de résurrection sera géré par une variable de résurection ajoutée à la classe des _Constantes_.
2. Le compteur est mis à jour pour le _WorldController_ lorsque le joueur meurt.
3. Lorsque le compteur est à zéros on affiche un message de défaite.

### Case de téléportation
On dira que lorsque le joueur marche sur la case de téléportation, il est envoyé sur une autre case visuellement identifiable. On implémentera un labyrinthe spécifique où l'utilisation d'une telle case est nécessaire si l'on souhaite atteindre l'arrivée.

1. Ajouter une nouvel asset dans l'inner-class _AssetCase_ de la classe _Case_.
2. Gérer l'effet lorsque le personnage se trouve sur la case dans le _WorldController_.

### Case de boue
On dira que lorsque le joueur marche sur la case de boue, il est grandement ralenti. 

1. Ajouter une nouvel asset dans l'inner-class _AssetCase_ de la classe _Case_.
2. Gérer l'effet lorsque le personnage se trouve sur la case dans le _WorldController_.

## Diagramme de séquence