# Projet Turtlebot
> Gaetan LAMOUR, Adrien JEANNEROT, Thibaut CHARLES

-----------------------------------------------------------------------------

# But
TODO

-----------------------------------------------------------------------------

# Installation ROS
TODO

## Beaglebone ARM

### Ubuntu ARM 12.04
L'installation de ROS s'est déroulée sans problèmes.

Cependant il manque des paquets Ubuntu (notamment l'interpréteur LISP) pour pouvoir installer les programmes liés au Turtlebot et à la base Kobuki.
Les paquets manquants n'étant pas disponibles dans les dépôts de Ubuntu ni sur des ppa communautaires, il aurait fallu les compiler soi même (et se débrouiller mieux que les packageurs de Canonical), ce qui était impossible dans les temps imposés.

Peut être qu'une version plus récente de Ubuntu aurait mis à disposition ces paquets, mais cela imposait de changer de version de ROS (vers Indigo).

### Angstrom + Beagle-ROS
Ici aussi l'installation de ROS s'est déroulée sans problèmes en suivant les instructions du [README](https://github.com/vmayoral/beagle-ros#getting-roscore-running).

Le problème est que l'installation de ROS est assez "exotique" et très minimale (ex: le script à sourcer est `/usr/local/share/ros-scripts/env.zsh` au lieu de `/opt/ros/hydro/setup.zsh` TODO Check).
Le `roscore` se lance sans problèmes mais les outils tels que `rosdep` ne sont pas disponibles, ce qui pose des difficultés pour l'installation des programmes du Turtlebot.

Après avoir compilé et installé rosdep depuis ses sources, il s'est avéré que celui ci ne reconnaissait pas la distribution utilisée et ne sait pas où placer les fichiers installés, ni où trouver les fichiers de conf de ROS, ni quels versions de packages télécharger.

## PC x86-64
Installation très rapide et sans problèmes de ROS et des programmes liés au Turtlebot (~1h30, téléchargements compris) sur un Ubuntu 12.04 64bit.

Une carte basée sur un processeur d'architecture x86-64 type Edison ou Galileo pourrait remplacer le Beaglebone Black car ils utilisent les mêmes packages que le PC utilisé dans notre cas.

-----------------------------------------------------------------------------

# ROS Nodes

## `itb_main`
TODO

## `itb_shellcmd`
Ce node est installé sur le Turtlebot et se comporte uniquement comme un listener: Lorsqu'il reçoit une chaîne de caractères, il l’exécute dans le shell par défaut.

Il sert par exemple à jouer des sons sur le turtlebot, ou à le faire parler:
```bash
# Jouer un fichier son
play ~/hey.ogg

# Parler
echo "Hello world" | espeak
```


-----------------------------------------------------------------------------

# Structure programme
TODO

----------------------------------------------
## Classe `Controller`

C'est le centre de décision du turtlebot.
Elle fournit également certaines fonctions pratiques pour faire parler le bot.

TODO

----------------------------------------------
## `main()`

TODO

----------------------------------------------
## xxxCallback

Fonctions de traitement des événements.
TODO

### buttonCallback
La fonction buttonCallback fournit un évènement d'appui sur bouton, un message est généré à chaque fois lors de l'appui ou le relachement d'un bouton.

### cliffCallback
La fonction cliffCallback fournit un évènement de détection de chute, un message est généré à chaque fois qu'un des capteurs de détection de chute s'active ou se désactive.

### bumperCallback
La fonction bumperCallback fournit un évènement de heurt, un message est généré à chaque fois lors de l'appui ou le relachement d'un bumper (pare-choc du robot).

### imgCallback

La fonction effectue un premier traitement de l'image de la Kinect reçue via souscription de l'event `/camera/rgb/image_color`:
```cpp
//Souscription à l'événement
sub_img = node->subscribe("/camera/rgb/image_color", 1, imgCallback);
```

L'image recue étant dans un format propre à ROS (`sensor_msgs::ImageConstPtr`), il faut la convertir en `cv::Mat` afin de pouvoir la traiter avec OpenCV.
La conversion se fait via la librairie [cv_bridge](http://wiki.ros.org/cv_bridge).
```cpp
//Conversion de l'image en matrice OpenCV noir & blanc
cv_ptr = cv_bridge::toCvCopy(msg, sensor_msgs::image_encodings::MONO8);
```
> Note: `cv_ptr->image` contient la matrice OpenCV, et non `cv_ptr`.

La gestion des événements dans ROS étant synchrone et bloquant, on lance un thread qui effectuera le traitement de l'image en parallèle du traitement des autres événements.
```cpp
//Thread c++11
thread t(imgProcessing, cv_ptr->image);//Création du thread
t.detach();//Destruction automatique du thread à la fin de son exécution
```
> Note: Une ligne a due être ajoutée au `CMakeList.txt` afin de compiler avec la standard library c++11
> `set(CMAKE_CXX_FLAGS "-std=c++0x ${CMAKE_CXX_FLAGS}")`
> (c++0x est l'ancien nom du c++11, le compilateur installé sur la machine étant ancien)

----------------------------------------------
## imgProcessing

Cette fonction encapsule tous les traitements de l'image de la kinect utilisant OpenCV (d'où le `using namespace cv;`)
Elle est exécutée en parallèle du reste du programme afin de ne pas gêner la boucle événementielle.

### Détection des cercles via `HoughCircle`

Les cercles sont détectés via transformée de Hough.
La détection ets assez capricieuse car l'algorithme détecte uniquement les cercles parfaits (si il apparaît ovale sur la caméra, il ne sera pas détecté)

Une fois le cercle détecté, on le suit via flot optique, ce qui permet un tracking du cercle moins capricieux (une fois que le cercle est détecté via Hough, on le suit "facilement")

### Tracking des cercles via flot optique

Le flot optique permet de détecter un mouvement de points caractéristiques entre deux images.

Les points caractéristiques sont choisis au moment de la détection du cercle avec Hough et sont suivis jusqu'à la prochaine détection d'un cercle avec Hough.

La position détectée de la cible est ensuite envoyée au Controller sous forme d'un flottant entre -1 et 1, qui décide alors quoi faire pour garder la cible au centre de sa vision (afin de la suivre).

-----------------------------------------------------------------------------

# Résultats

TODO