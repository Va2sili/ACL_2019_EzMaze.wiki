# LibGDX - Outils de Build
<p>Première approche de Gradle & configuration pour notre projet</p>

![GRADLE](https://github.githubassets.com/images/icons/actions/gradle.svg)

<p>François-Marchal Marius - Guehi Carl - LeBihan Willam - Poujon Adrien</p>
<p>2019 ACL-ENSEM-ISN2A</p>

## Sommaire
[INTRODUCTION](https://github.com/Va2sili/ACL_2019_EzMaze/wiki/GRADLE#intoduction)

[I/ LibGDX : Une architecture imposée](https://github.com/Va2sili/ACL_2019_EzMaze/wiki/GRADLE#i-libgdx--une-architecture-impos%C3%A9e)

[II/ Gradle & notre projet : parcours des différents fichiers](https://github.com/Va2sili/ACL_2019_EzMaze/wiki/GRADLE#ii-gradle--notre-projet--parcours-des-diff%C3%A9rents-fichiers)

[    1. Les Gradlew](https://github.com/Va2sili/ACL_2019_EzMaze/wiki/GRADLE#1--les-gradlew)

[    2. Le gradle-wrapper.properties](https://github.com/Va2sili/ACL_2019_EzMaze/wiki/GRADLE#2--le-gradle-wrapperproperties)

[    3. Le build.gradle de la racine du projet](https://github.com/Va2sili/ACL_2019_EzMaze/wiki/GRADLE#3--le-buildgradle-de-la-racine-du-projet)

[    4. Le build.gradle du dossier desktop](https://github.com/Va2sili/ACL_2019_EzMaze/wiki/GRADLE#4--le-buildgradle-du-dossier-desktop)

[5- Le build.gradle du dossier core](https://github.com/Va2sili/ACL_2019_EzMaze/wiki/GRADLE#5--le-buildgradle-du-dossier-core)

[6- Et c'est pas fini !](https://github.com/Va2sili/ACL_2019_EzMaze/wiki/GRADLE#6--et-cest-pas-fini-)

## Intoduction
Dans ce document, on se propose une étude sommaire de l’outil de build _GRADLE_. On commencera par expliquer pourquoi nous sommes amenés à utiliser cet outil dans le cadre de l’utilisation de libGDX, ce qui nous permettra au passage de justifier de l’architecture -en terme d’arborescence des dossiers- de notre projet.

La suite du document consistera en une navigation explicative au sein des différents fichiers nécessaires au bon fonctionnement du build.

Au cours de cette navigation, on donnera un aperçu des difficultés et des bugs rencontrés tout au long de la mise en place de l’outil de build. Ce faisant, les diverses modifications apportées aux fichiers de build seront expliquées et justifiées.

## I/ LibGDX : Une architecture imposée

LibGDX est un framework dont l’objectif est d’apporter une aide aux développeurs dans la création et le déploiement de jeux vidéos. Ce framework permet non-seulement de réaliser des jeux exécutables sur Desktop (Windows, Linux, …), mais offre aussi la possibilité de développer des jeux s’exécutant sur Android, différents iOS, ou dans des navigateurs web, par le biais d’HTML.

Pour garantir le bon développement de projets qui peuvent être multi-plateforme, libGDX s’appuie sur l’arborescence de fichiers suivante :

      1. Un dossier “core” : qui contient toutes les informations importantes du logiciel, et en particulier la logique de jeu;

      2. Un dossier par plateforme de développement, par exemple _“Desktop”_ : qui contient une unique classe pour mettre en place le Launcher propre à la plateforme qui nous intéresse;

      3. Un dossier _“Gradle”_ : qui contient les informations importantes pour Gradle, notamment la version qui est utilisée

Dans notre cas on se retrouve donc avec une racine de projet qui se présente comme sur l’image suivante :

![rootProjet](https://github.com/Sutcenes/EzMazeWikiSource/blob/master/Images_WIKI/rootProjet.png)

On voit que le _SETUP_ par défaut de libGDX inclut en outre les fichiers nécessaires au déploiement du projet, basés sur l’outil de build Gradle. C’est parce que libGDX utilise par défaut l’outil de build Gradle que nous serons amenés au cours de ce projet à l’utiliser à notre tour. En effet, en ne nous éloignant pas excessivement de la structure normale d’un projet libGDX, nous pourrons plus facilement trouver de l’aide si rencontrons des difficultés dans la suite du projet. Au contraire, choisir une configuration exotique par rapport au _SETUP_ traditionnel de libGDX pourrait nous faire perdre du temps en faisant apparaître des erreurs dont la ou les sources ne seraient pas facilement identifiables.

## II/ Gradle & notre projet : parcours des différents fichiers
### 1- Les Gradlew

La racine du projet présente deux fichiers nommés _gradlew_ et _gradlew.bat_. Le premier fichier permet de démarrer l’outil de build Gradle dans le cas où l’on se trouve sur une machine Unix, le second (le .bat) permet de faire de même mais dans un environnement Windows.

Dans les deux cas, le rôle du fichier est donc identique. On commence par aller chercher le jdk de java, on fait pour cela appel à la variable d’environnement système _JAVA\_HOME_. Il faut par conséquent avoir correctement configuré cette variable. Sur Windows, on recherchera dans le menu démarrer “variables environnement” et on se rendra sur :

![VariablesEnvironnentSystème](https://github.com/Sutcenes/EzMazeWikiSource/blob/master/Images_WIKI/variableEnvironnementSysteme.png)

La fenêtre est alors la suivante : 

![FenetreVariableEnvironnement](https://github.com/Sutcenes/EzMazeWikiSource/blob/master/Images_WIKI/fenetreVariableSysteme.png)

On clique ensuite sur le bouton _Variables d’environnement…_ et dans la fenêtre qui s’ouvre on choisit le bouton _Nouvelle…_ . Une nouvelle fenêtre s’ouvre alors, où l’on peut entrer le nom et le chemin de notre variable d’environnement _JAVA\_HOME_ :

![CreerJAVA_HOME](https://github.com/Sutcenes/EzMazeWikiSource/blob/master/Images_WIKI/fenetreNouvelleVariable.png)

Dans le fichier _gradlew.bat_, on a : 
```batch
@rem Set local scope for the variables with windows NT shell
if "%OS%"=="Windows_NT" setlocal

set DIRNAME=%~dp0
if "%DIRNAME%" == "" set DIRNAME=.
set APP_BASE_NAME=%~n0
set APP_HOME=%DIRNAME%

@rem Add default JVM options here. You can also use JAVA_OPTS and GRADLE_OPTS to pass JVM options to this script.
set DEFAULT_JVM_OPTS="-Xmx64m" "-Xms64m"

@rem Find java.exe
if defined JAVA_HOME goto findJavaFromJavaHome

set JAVA_EXE=java.exe
%JAVA_EXE% -version >NUL 2>&1
if "%ERRORLEVEL%" == "0" goto init

echo.
echo ERROR: JAVA_HOME is not set and no 'java' command could be found in your PATH.
echo.
echo Please set the JAVA_HOME variable in your environment to match the
echo location of your Java installation.

goto fail
:findJavaFromJavaHome
set JAVA_HOME=%JAVA_HOME:"=%
set JAVA_EXE=%JAVA_HOME%/bin/java.exe

if exist "%JAVA_EXE%" goto init

echo.
echo ERROR: JAVA_HOME is set to an invalid directory: %JAVA_HOME%
echo.
echo Please set the JAVA_HOME variable in your environment to match the
echo location of your Java installation.

goto fail
```

On voit que l’on va à l’adresse de _JAVA\_HOME_ pour récupérer _java.exe_ dans le dossier /bin. Dans le cas où _JAVA\_HOME_ n’est pas trouvé, l’invite de commande renverra une erreur indiquant que le chemin est mal défini. Une erreur est aussi renvoyée dans le cas où _JAVA\_HOME_ est trouvée mais pointe sur une adresse ne correspondant pas au JDK attendu. 

Si tout se déroule correctement, le code passe à la phase _init_ :
```batch
:init
@rem Get command-line arguments, handling Windows variants

if not "%OS%" == "Windows_NT" goto win9xME_args
```
Dans cette phase, on commence par vérifier la version de l’OS sur laquelle on est en train d’exécuter nos commandes. Cela permet de mettre à jour certaines variables si l’on ne se trouve pas sur l’OS attendu (Windows_NT, puisque l’on est dans le .bat qui ne concerne que Windows). Dans tous les cas, on arrive à l’étape _execute_ :
```batch
:execute
@rem Setup the command line

set CLASSPATH=%APP_HOME%\gradle\wrapper\gradle-wrapper.jar

@rem Execute Gradle
"%JAVA_EXE%" %DEFAULT_JVM_OPTS% %JAVA_OPTS% %GRADLE_OPTS% "-Dorg.gradle.appname=%APP_BASE_NAME%" -classpath "%CLASSPATH%" org.gradle.wrapper.GradleWrapperMain %CMD_LINE_ARGS%

:end
```
On crée la variable _CLASSPATH_ qui pointe sur l'adresse du _graddle-wrapper.jar_, puis on se rend à cette adresse et on exécute le .jar pour démarrer la construction du build.

### 2- Le gradle-wrapper.properties

Pour exécuter le _graddle-wrapper.jar_, il va falloir consulter les propriétés avec lesquelles on veut lancer notre build sous Gradle. C'est pourquoi on trouve, dans le même dossier, un second fichier nommé _gradle-wrapper.properties_. Ce fichier contient les quelques lignes suivantes : 
```groovy
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-5.4.1-bin.zip
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

La ligne qui nous intéresse particulièrement ici est la ligne définissant la variable _distributionUrl_. On peut en effet remarquer qu'elle va aller chercher la distribution 5.4.1 de gradle. Cependant, nous souhaitons utiliser la version 6.0.1, qui est plus récente et se comporte mieux avec libGDX. On remplace donc dans ce fichier la ligne concernée par une nouvelle ligne : 
```groovy
distributionUrl=https\://services.gradle.org/distributions/gradle-6.0.1-bin.zip
```

Gradle pourra enfin se lancer correctement et commencer la véritable tâche que l'on s'était proposée : déployer notre projet.

### 3- Le build.gradle de la racine du projet

Retournons dans la racine du projet. Cette fois, nous nous intéressons au fichier _build.gradle_. On peut réduire gradle à deux types de possibilités : soit il forme des projets (_project_), soit il exécute des tâches (_task_). En général, former un projet nécessite d'exécuter une à plusieurs tâches. Le fichier qui nous intéresse fait notamment référence à deux _project_ : 
```groovy
project(":desktop") {
    apply plugin: "java-library"


    dependencies {
        implementation project(":core")
        api "com.badlogicgames.gdx:gdx-backend-lwjgl:$gdxVersion"
        api "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-desktop"
        api "com.badlogicgames.gdx:gdx-box2d-platform:$gdxVersion:natives-desktop"
        
    }
}

project(":core") {
    apply plugin: "java-library"


    dependencies {
        api "com.badlogicgames.gdx:gdx:$gdxVersion"
        api "com.badlogicgames.gdx:gdx-box2d:$gdxVersion"
        
    }
}
```

Les deux _project_ sont _:core_ et _:desktop_. Il n'y a rien de particulier indiqué entre les accolades qui suivent ces projets mis à part quelques dépendances. Pour aller chercher les _task_ supplémentaires à exécuter sur ces _project_, le fichier _setting.gradle_ comporte l'unique ligne suivante : 
```groovy
include 'desktop', 'core'
```

Et se charge donc de faire référence à deux fichiers de build que nous parcourrons dans les parties 3 et 4.

Dans le cadre de notre projet, nous faisons appel à une libraire externe à libGDX, l'outil [Texture Packer](https://github.com/libgdx/libgdx/wiki/Texture-packer), uniquement sous forme de code et non sous sa forme user-friendly. Dans notre code, on fait donc plusieurs fois appel à cette librairie et la compilation du programme ne peut se dérouler correctement qu'uniquement si la librairie, nommée _runnable-texturepacker_, est ajoutée au build. Pour ce faire on modifie la partie concernant le _:desktop_ du code du _build.gradle_ : 
```groovy
project(":desktop") {
    apply plugin: "java-library"

    dependencies {
        //On ajoute spécifiquement la ligne suivante : 
	implementation files("libs/runnable-texturepacker.jar")

        implementation project(":core")
        api "com.badlogicgames.gdx:gdx-backend-lwjgl:$gdxVersion"
        api "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-desktop"
        api "com.badlogicgames.gdx:gdx-box2d-platform:$gdxVersion:natives-desktop"
        
    }
}
```

La librairie _runnable-texturepacker.jar_ devra donc être placée dans un dossier _libs_ lui-même situé dans le dossier _desktop_ de la racine du projet (le processus réel a été de créer le dossier _desktop/libs_ et d'y placer la librairie _runnable-texturepacker.jar_ lors du développement sous _eclipse_, puis d'ajouter en conséquence cette ligne d'implémentation, de sorte que la librairie soit trouvée au bon chemin).

Pour l'instant, si l'on lance le build, on se retrouve avec un fichier de la forme _build-1.0.jar_. Ce nommage du fichier est doublement problématique. D'abord, si l'on réalise une modification dans le code et que l'on souhaite relancer le build, alors le fichier _build-0.1.jar_ est écrasé. En d'autre terme, toute version nouvelle écrase la précédente sans possibilité de conserver l'évolution des builds (sauf si l'on décide de les renommer à la main une fois créés...). D'autre part, il est clair que le nom donné au build ne convient absolument pas à notre projet et qu'il n'a pas de sens précis. 

Pour répondre à ces deux problèmes, on commence par définir une nouvelle méthode dans le fichier _build.gradle_ de la racine du projet : 
```groovy
 def getDate(){
	def date = new Date()
	def formattedDate = date.format('HHmmss_ddMMyyyy')
	return formattedDate
}
```

La méthode _getDate()_ ainsi définie récupère la date courante sur la machine, et la formate de sorte qu'elle soit écrite sous la forme _HeureHeureMinuteMinuteSecondeSeconde\_JourJourMoisMoisAnneeAnnee_. Ce faisant on peut ajouter entre les accolades de _allprojects_ la spécification de la _version_ créée par le build en cours d'exécution : 
```groovy
allprojects {

    //On se contente de remplacer 'version = "1.0"' par la ligne suivante :
    version = "sprint.1-build-"+getDate()
	
    ext {
		
        appName = "ez-maze"
        gdxVersion = '1.9.10'
        roboVMVersion = '2.3.8'
        box2DLightsVersion = '1.4'
        ashleyVersion = '1.7.0'
        aiVersion = '1.8.0'
    }

    repositories {
        mavenLocal()
        mavenCentral()
        jcenter()
        google()
        maven { url "https://oss.sonatype.org/content/repositories/snapshots/" }
        maven { url "https://oss.sonatype.org/content/repositories/releases/" }
    }
}
```
De cette façon le build créé sera maintenant de la forme _build-sprint.1-build-HHmmss\_ddMMyyyy.jar_. Reste encore à modifier la première occurrence de build afin d'afficher en lieu et place le véritable nom de notre projet : _"EzMaze"_. Ce dernier ajustement va nécessiter de s'aventurer encore un peu plus loin dans les fichiers de build de Gralde.

### 4- Le build.gradle du dossier _desktop_

Le premier _project_ a être appelé dans le _build.gradle_ de la racine du projet est _project(":desktop")_. On a vu que les tâches qui s'exécutent dans ce _project_ sont en réalité définies dans un autre fichier de build, lequel est rattaché au build de la racine du projet par le fichier _settings.gradles_ et la commande
```
include 'desktop', 'core'
```

C'est par conséquent en se rendant dans le dossier _desktop_ que nous pouvons continuer notre expédition en terres gradleliennes. Ici, on trouve de nouveau un fichier _build.gradle_. Cette fois, il a la forme suivante : 
```groovy
apply plugin: "java"

sourceCompatibility = 1.7
sourceSets.main.java.srcDirs = [ "src/" ]
sourceSets.main.resources.srcDirs = ["../core/assets"]

project.ext.mainClassName = "com.mygdx.ezmaze.desktop.DesktopLauncher"
project.ext.assetsDir = new File("../core/assets")

task run(dependsOn: classes, type: JavaExec) {
    main = project.mainClassName
    classpath = sourceSets.main.runtimeClasspath
    standardInput = System.in
    workingDir = project.assetsDir
    ignoreExitValue = true
}

task debug(dependsOn: classes, type: JavaExec) {
    main = project.mainClassName
    classpath = sourceSets.main.runtimeClasspath
    standardInput = System.in
    workingDir = project.assetsDir
    ignoreExitValue = true
    debug = true
}

task dist(type: Jar) {
    manifest {
        attributes 'Main-Class': project.mainClassName
    }
    from {
        configurations.compileClasspath.collect { it.isDirectory() ? it : zipTree(it) }
    }
    with jar
}


dist.dependsOn classes
```
Dans ce fichier, on commence par charger certaines adresses de dossiers qui seront utiles par la suite. On repère immédiatement la présence de trois _task_ : une tâche _run_, une tâche _debug_ ainsi qu'une tâche _dist_. On pourra appeler l'une ou l'autre de ces _task_ depuis la commande lorsque nécessaire. La _task_ _run_ permettra de lancer directement le programme, la _task_ _debug_ permettra de lancer le programme en mode _debug = true_ et la _task_ _dist_ permettra de créer le fichier .jar. C'est donc cette dernière _task_ _dist_ qui nous intéresse dans le cadre du déploiement de notre projet. Et c'est aussi dans celle-ci que l'on va pouvoir remplacer la première itération du mot "build" dans le nom du .jar exécutable actuellement créé par l'outil de build : 
```
task dist(type: Jar) {
    //On ajoute cette ligne pour spécifier le nom du build à créer !
    baseName = "EzMaze"

    manifest {
        attributes 'Main-Class': project.mainClassName
    }
    from {
        configurations.compileClasspath.collect { it.isDirectory() ? it : zipTree(it) }
    }
    with jar
}
```

Dorénavant, le fichier .jar exécutable créé par lancement du build est de la forme _EzMaze-sprint.1-build-HHmmss_ddMMyyyy_.

### 5- Le build.gradle du dossier _core_

Si on lance à présent le build avec gradle en utilisant l'option _--debug_ ou l'option _--info_, on se rend compte qu'il demeure quelques erreurs lors de la lecture des classes. Une attention particulière aux messages d'erreurs affichés permet de se rendre compte que ces erreurs proviennent en fait uniquement des commentaires faits tout au long du code. Plus particulièrement, ce sont certains caractères spécifique propre au français (comme les accents par exemple) qui semble provoquer l'apparition d'erreurs (négligeables mais tout de même présentes) dans le déploiement du projet. 

Le _build.gradle_ du dossier _core_ présente le code suivant : 
```groovy
apply plugin: "java"

sourceCompatibility = 1.7
[compileJava, compileTestJava]*.options*.encoding = 'UTF-8'

sourceSets.main.java.srcDirs = [ "src/" ]
```

Puisque l'ensemble des classes composant le projet se trouvent dans les sous-dossiers du dossier _core_ (par construction sur _eclipse_), on est bien obligé d'utiliser le plugin _"java"_ et de lancer les compilations avec le compilateur java. Cependant, l'encoding ici proposé, _'UTF-8'_, ne correspond en fait pas à celui utilisé au sein d'_eclipse_. On choisit donc l'encoding adapté _'Cp1252'_, et les erreurs de lecture sont dès lors absentes.

A ce stade, après avoir réaliser toutes les opérations indiquées au-dessus dans cette page, on est finalement en mesure de lancer l'outil de build avec gradle sans obtenir d'erreur. OUF !

### 6- Et c'est pas fini !

Mais cependant, si l'on a l'intention d'utiliser l'exécutable .jar que l'on vient de créer (et on a effectivement l'intention de le faire, sinon à quoi bon avoir fait tout ce qui précède...) on risque d'avoir une mauvaise surprise. En effet, au double-clic la fenêtre de jeu se lance effectivement, mais seulement pour quelques secondes avant de se refermer ! Que s'est-il passé ?

Pour le savoir, on réessaie l'exécution du build .jar à partir du shell. Cette fois, on a accès à l'erreur qui provoque la fermeture de la fenêtre. Il s'agit d'un problème dans la résolution de certains chemins d'adresse relatifs qui ne fonctionnent plus dans le .jar. En particulier, c'est le chargement des images qui pose problème. Pour mieux comprendre, on décide de jeter un coup d'oeil à l'intérieur du .jar, en utilisant 7zip ou WinRAR par exemple. 

![dansLeJar](https://github.com/Sutcenes/EzMazeWikiSource/blob/master/Images_WIKI/dansLeJar.png)

On remarque que les images sont pourtant bien là ! 

Pour remédier à ce problème, c'est donc le code java qu'il faut modifier. Pour ce faire, on indique à _eclipse_ que le dossier _assets_ du dossier _core_ constitue sont dossier de travail (_Working Directory_). On remarquera que c'est aussi ce qui est fait dans le fichier _desktop/build.gradle_ où l'on a : 
```groovy
project.ext.mainClassName = "com.mygdx.ezmaze.desktop.DesktopLauncher"
project.ext.assetsDir = new File("../core/assets");

//Puis plus loin dans le code : 
workingDir = assetsDir
```
On modifie ensuite les chemins utilisés en java en considérant que l'on se trouve déjà dans le dossier _core/assets_. Cette fois, on peut lancer le .jar exécutable du projet correctement : la fenêtre de jeu reste ouverte et toutes les commandes répondent comme espéré.