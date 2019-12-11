# BACKLOG : Sprint 2

Pour ce deuxième sprint, on se propose d'abord d'améliorer le système de monstres. On voudrait que le personnage puisse attaquer les monstres présents sur le plateau, on voudrait aussi ajouter un système résurrection du personnage (on a la droit à trois essais pour rejoindre la case de fin avant de faire _game over_). On voudrait en outre ajouter des cases spécifiques, en particulier, on voudrait introduire une case de téléportation ainsi qu'une case de boue qui ralentirait le joueur. 

En outre, on voudrait aussi mettre en place une interface graphique utilisateur (GUI) qui permette d'afficher le temps écoulé depuis le début du jeu, le nombre de monstres battus ainsi que le nombre de résurrections restantes pour le personnage. Enfin, on voudrait améliorer l'affichage du jeu en permettant au personnage de modifier son orientation suivant la direction qu'il suit (l'image du personnage changerait).

## SPRINT 1 - Héritage des objectifs non-atteints

## SPRINT 2
On définit ci-après, par ordre de priorité les caractéristiques à mettre en place.

1. Attaquer les monstres
2. Système de résurrection
3. Case de téléportation
4. Case de boue
5. GUI
6. Image dynamique pour le personnage

## Diagramme de classes

On ajoute :
Une inner-class _policeEcriture_ à la class Assets. Et on définit 3 typographies (petit, moyen, gros). Pour utiliser ce nouvel Asset, On ajoute un attribut _OrthographicCamera cameraEcriture_ dans notre WorldRenderer. On y associe autant de méthodes que nécessaire : une méthode pour l'affichage de chaque élément.

1. _renderNbResu()_
2. _renderTime()_
3. _renderNbMonstresTues()_

On compilera toutes ces méthodes dans une méthode _renderInterfaceGraphiqueUtilisateur()_. Celle-ci sera appelée dans la méthode _render()_ de la même classe _WorldRenderer_.

## Diagramme de séquence