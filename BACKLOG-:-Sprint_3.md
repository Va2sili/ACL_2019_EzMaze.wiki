# BACKLOG : Sprint 3

Pour ce troisième sprint, on se propose de mettre en place de nouvelles entités ennemis qui seraient dotés d'une meilleure intelligence artificielle. On voudrait aussi revenir sur l'implémentation des cases de téléportation de sorte que l'on puisse enfin paramétrer leur case de destination comme il nous plait. Pour finir, nous souhaiterions complété l'interface utilisateur d'un menu qui pourrait permettre de sélectionner le niveau à jouer.


## SPRINT 3
On définit ci-après, par ordre de priorité les caractéristiques à mettre en place.

1. Nouveaux monstres Intelligents
2. Paramétrage des cases TP
3. Implémentation d'un menu de sélection des niveaux



## Diagramme de classes
__Faire clic-droit ouvrir dans un nouvel onglet pour avoir un aperçu plus détaillé !__
![ClassesSprint2](https://github.com/Sutcenes/EzMazeWikiSource/blob/master/Images_WIKI/ClassFinale.png)

### Monstres Intelligents
Dans l'implémentation des monstres intelligents, on s'inspirera des intelligences artificielles utilisées dans PacMan. On implémentera deux monstres : une tête chercheur qui se contentera de poursuivre le joueur, infligera peu de dégâts, et ne pourra pas être attaquée; un zombie qui se déplacera très rapidement et pourra tuer le joueur quasi-instantanément. Le zombie sera tuable via l'orbe de feu et l'emplacement de sa mort sera alors hanté par un fantôme.

### Paramétrage case TP
On ajoutera un système de fichiers textes lus aux chargement des niveaux. Le fichier texte comportera les informations nécessaires pour décrire les liens entre les cases de téléportation.

### Menu 
L'implémentation du menu sera la plus difficile. Il va falloir bouleverser l'organisation de nos classes d'affichage afin de pouvoir implémenter différents écrans de jeu. Cela passera par la mise en place d'une fenêtre principale composée d'un écran de jeu et d'un écran de menu. On pourra passer de l'un à l'autre via la pression de la touche _échap_. Il nous faudra aussi introduire un système de sélection sur le menu. 

## Rétrospective

Lors de ce sprint particulièrement court, nous avons pu implémenter pleinement deux objectifs sur les trois objectifs fixés. Nous ne sommes cependant pas trop critique sur notre résultat car nous savions que le temps imparti ne nous permettrait probablement pas de venir à bout de tous les changements structurels engagés par l'implémentation d'un menu. 

Si les monstres à intelligence artificielle et le paramétrage des cases de téléportation ont donc bien été mis en place, c'est du côté de l'implémentation du menu que nous n'avons pas pu atteindre nos objectifs. La mise en place de plusieurs écrans s'est révélée moins évidente que prévu et il a fallut se replonger dans la lecture de différents wiki et autres tutoriels sur libgdx pour avoir une nette idée de ce qu'il fallait faire. L'écran correspondant au menu est bien implémenté, et l'on peut effectivement passer du menu au jeu en pressant _échap_. Cependant, le menu est vide et n'a à ce jour pas de réelle utilité.