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

## Rétrospective

Lors du sprint 2, nous avons disposé de plus de temps. Malgré les contrariétés rencontrées au cours du sprint 1 (objectifs pas tous atteints, difficultés à utiliser Git) nous avons tout de même décidé de prévoir l'implémentation de très nombreuses nouvelles fonctionnalités. Le temps disponible nous a permis d'effectivement mettre en place l'ensemble des objectifs que nous nous étions fixés. En cela, nous sommes particulièrement satisfaits de notre travail. En outre, nous avons aussi pu laisser vaquer notre imagination pour introduire des concepts imprévus : notamment les fantômes et les caisses que l'on peut pousser.

On regrette cependant que certaines de nos implémentations ne répondent pas exactement à ce que nous avions imaginé. En particulier, nous n'avons pas mis en place d'attaque au corps à corps (nous avons préféré nous tourner vers un système de projectiles) qui auraient pues apporter un plus au jeu (cependant la poussée de caisse n'est en fait pas très éloignée d'une forme d'attaque au corps à corps). D'autre part et quant à l'implémentation des cases téléportations, on est encore peu satisfait du mode de fonctionnement mis en place. En effet, il n'est pour le moment pas possible de choisir lors de la conception du niveau vers quelle case de téléportation de destination une case de téléportation de départ nous conduira (chaque case de téléportation conduit en effet toujours à la case de destination qui se trouve au même rang dans une liste donnée). 
Enfin, il est à noter que nous n'avons pas su implémenter une IA pour le monstre du labyrinthe et que celui-ci se contente pour l'instant de déambuler le long des murs.

Même si nous avons par ailleurs continuer à travailler en groupe, nous avons mieux su tirer profit de Git au cours de ce sprint. Nous avons développé une organisation combinant GitHub avec facebook, de sorte que chaque push vers le dépôt à distance soit notifié à tous les membres du groupe afin que nul n'oublie de pull lorsque nécessaire. 

Dans d'éventuels sprint suivants, il faudrait que les spécifications du backlog soient mieux détaillées. On gagnerait en effet en temps et en efficacité si la précision était accrue dès le début et nous fixait des objectifs clairs et détaillés. Cependant, nous avons aimés pouvoir bénéficier d'une certaine liberté d'imagination lors du développement des différents aspects du jeu et il nous semble que cela reste fécond. Dans l'idéal il faudrait donc trouver un compromis entre clarté, précision et degré de liberté pour que le jeu puisse se développer dans une direction maîtrisées tout en laissant place à un certain degré d'indétermination qui peut se révéler intéressant.