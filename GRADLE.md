# LibGDX - Outils de Build
<p>Première approche de Gradle & configuration pour notre projet</p>

![GRADLE](https://github.githubassets.com/images/icons/actions/gradle.svg)

<p>François-Marchal Marius - Guehi Carl - LeBihan Willam - Poujon Adrien</p>
<p>2019 ACL-ENSEM-ISN2A</p>

## Sommaire
INTRODUCTION

HYPOTHÈSE

MATÉRIEL

PROCÉDURE

DONNÉES

RÉSULTATS

CONCLUSION

RÉFÉRENCES

## Intoduction
<p>Dans ce document, on se propose une étude sommaire de l’outil de build _GRADLE_. On commencera par expliquer pourquoi nous sommes amenés à utiliser cet outil dans le cadre de l’utilisation de libGDX, ce qui nous permettra au passage de justifier de l’architecture -en terme d’arborescence des dossiers- de notre projet.</p>
<p>La suite du document consistera en une navigation explicative au sein des différents fichiers nécessaires au bon fonctionnement du build. </p>
<p>Au cours de cette navigation, on donnera un aperçu des difficultés et des bugs rencontrés tout au long de la mise en place de l’outil de build. Ce faisant, les diverses modifications apportées aux fichiers de build seront expliquées et justifiées.</p>

## I/ LibGDX : Une architecture imposée
<p>LibGDX est un framework dont l’objectif est d’apporter une aide aux développeurs dans la création et le déploiement de jeux vidéos. Ce framework permet non-seulement de réaliser des jeux exécutables sur Desktop (Windows, Linux, …), mais offre aussi la possibilité de développer des jeux s’exécutant sur Android, différents iOS, ou dans des navigateurs web, par le biais d’HTML. </p>
<p>Pour garantir le bon développement de projets qui peuvent être multi-plateforme, libGDX s’appuie sur l’arborescence de fichiers suivante :</p>

      1. Un dossier “core” : qui contient toutes les informations importantes du logiciel, et en particulier la logique de jeu;

      2. Un dossier par plateforme de développement, par exemple _“Desktop”_ : qui contient une unique classe pour mettre en place le Launcher propre à la plateforme qui nous intéresse;

      3. Un dossier _“Gradle”_ : qui contient les informations importantes pour Gradle, notamment la version qui est utilisée

Dans notre cas on se retrouve donc avec une racine de projet qui se présente comme sur l’image suivante :

![rootProjet](https://github.com/Va2sili/ACL_2019_EzMaze/blob/master/Images_WIKI/rootProjet.png)

On voit que le _SETUP_ par défaut de libGDX inclut en outre les fichiers nécessaires au déploiement du projet, basés sur l’outil de build Gradle. C’est parce que libGDX utilise par défaut l’outil de build Gradle que nous serons amenés au cours de ce projet à l’utiliser à notre tour. En effet, en ne nous éloignant pas excessivement de la structure normale d’un projet libGDX, nous pourrons plus facilement trouver de l’aide si rencontrons des difficultés dans la suite du projet. Au contraire, choisir une configuration exotique par rapport au _SETUP_ traditionnel de libGDX pourrait nous faire perdre du temps en faisant apparaître des erreurs dont la ou les sources ne seraient pas facilement identifiables.

## II/ Gradle & notre projet : parcours des différents fichiers
### 1- Les Gradlew

La racine du projet présente deux fichiers nommés _gradlew_ et _gradlew.bat_. Le premier fichier permet de démarrer l’outil de build Gradle dans le cas où l’on se trouve sur une machine Unix, le second (le .bat) permet de faire de même mais dans un environnement Windows.

Dans les deux cas, le rôle du fichier est donc identique. On commence par aller chercher le jdk de java, on fait pour cela appel à la variable d’environnement système _JAVA\_HOME_. Il faut par conséquent avoir correctement configuré cette variable. Sur Windows, on recherchera dans le menu démarrer “variables environnement” et on se rendra sur :







