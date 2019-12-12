# BACKLOG : SPRINT 1

Pour ce premier sprint, on se propose d'abord de mettre en place une interface graphique. Celle-ci permettra d'afficher le labyrinthe en tant que tel avec ses murs. Le joueur pourra voir son personnage apparaître dans le labyrinthe, sur une case prédéfinie, et pourra alors se déplacer dans le labyrinthe avec une combinaison de touches. Il ne pourra pas traverser les murs.
On ajoutera une case d'arrivée, appelée EzCase, qui permet au joueur de finir le jeu : il s'agit du but du jeu. En outre, on mettra en place un ou plusieurs monstres au sein du labyrinthe. Ces derniers provoqueront une remise à zéros du jeu s'ils sont rencontrés par le joueur.

## SPRINT 1
On définit ci-après, par ordre de priorité les caractéristiques à mettre en place.

1. Déplacer sur plateau
2. On ne peut pas traverser les murs
3. Case trésor pour gagner, finir le jeu
4. Instancier des monstres et déplacement

## Diagramme de séquence pour le déplacement

## Rétrospective
A la fin de ce premier sprint, on peut voir que seules trois fonctionnalités sur quatre ont pu être effectivement implémentées. Cela traduit une ambition trop importante de notre part et nécessitera donc une correction de nos projections pour la suite du projet.

En outre, on a aussi pu voir que l'organisation pouvait poser problème. En particulier, nous n'avons pas su profiter pleinement de l’outil de travail de groupe que constitue GitHub. En effet, notre manque d'expérience avec la plateforme de travail nous a grandement ralenti dans l'avancement de notre projet. C'est pour cela que la case de fin ne figure pas dans la version délivrée : il y a eu des difficultés pour push cette modification du projet. A plusieurs reprises, pour éviter les difficultés, nous sommes passés par l'utilisation d'un système D par clef USB. Dans la suite du projet, nous devrions être plus apte à utiliser GitHub et cela pourra faciliter notre travail.

D'autre part, une fonctionnalité additionnelle non demandée a été mise en place au cours de ce premier sprint. Il s'agit de la possibilité de zoomer et de déplacer la caméra sur le plateau de jeu. Pour cela, il suffit d'appuyer sur entrée et de déplacer la caméra avec les flèches directionnelles du clavier. Le zoom in se fait avec la touche 'I' et le zoom Out avec la touche 'O'. 'U' permet de réinitialiser la vue de la caméra. Au regard de l'absence des autres fonctionnalités du programme, on peut se dire que l'on voit ici la marque d'un certain manque de respect de l'organisation prévue, qui devra aussi être surveillé pour le sprint 2.

Cependant, le temps passé à débloquer le build avec gradle et à travailler sur les classes et leur organisation nous permettra probablement de gagner du temps pour la suite du projet. De plus, puisque le travail sur Github était difficile pour nous, cela nous a poussé à travailler plus souvent les uns avec les autres, sur une même machine, ce qui permet à chacun d'avoir une vision d'ensemble du code, qu'il faudra préserver dans la suite du projet.