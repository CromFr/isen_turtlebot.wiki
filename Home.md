# Projet Turtlebot
> Gaetan LAMOUR, Adrien JEANNEROT, Thibaut CHARLES

-----------------------------------------------------------------------------

# But
Le but du projet Turtlebot est de se familiariser avec un middleware, en l'occurrence ROS (Robot Operating System). En travaillant avec une base de développement Kobuki, qui intègre déjà de nombreuses classes pour agir sur les entrées et sorties du robot, il a été possible de développer un programme fonctionnel en une quinzaine d'heures, chose qui n'aurait pas été possible s'il avait fallu partir de rien. Il a aussi été possible de découvrir la vaste communauté autour de ROS, qui permet de résoudre rapidement les problèmes qui peuvent être rencontrées en cours de développement.

# Choix de la mission du robot
Il a été décidé de réaliser un turtlebot communicatif, avec comme mission principale d’acquérir un cercle à l'aide de sa caméra kinect et de le suivre en tournant si nécessaire.
D'autres options lui ont aussi étés ajoutées, comme la surveillance de sa propre sécurité : En cas de détection d'un vide devant lui ou d'une rencontre avec un mur ou un pied de chaise, le robot arrête sa mission principale pour se mettre à l'abri, souvent en reculant.
L'objectif étant la découverte de ce Turtlebot, des fonctions rigolotes lui ont été programmées, comme sa capacité à commenter tout ce qui lui arrive de manière originale, et avec la voix de GLaDOS du jeu-vidéo Portal.

-----------------------------------------------------------------------------

# Installation ROS

## Beaglebone ARM

### Ubuntu ARM 12.04
L'installation de ROS s'est déroulée sans problèmes.

Cependant il manque des paquets Ubuntu (notamment l'interpréteur LISP) pour pouvoir installer les programmes liés au Turtlebot et à la base Kobuki.
Les paquets manquants n'étant pas disponibles dans les dépôts de Ubuntu ni sur des ppa communautaires, il aurait fallu les compiler soi même (et se débrouiller mieux que les packageurs de Canonical), ce qui était impossible dans les temps imposés.

Peut être qu'une version plus récente de Ubuntu aurait mis à disposition ces paquets, mais cela imposait de changer de version de ROS (vers Indigo).

### Angstrom + Beagle-ROS
Ici aussi l'installation de ROS s'est déroulée sans problèmes en suivant les instructions du [README](https://github.com/vmayoral/beagle-ros#getting-roscore-running).

Le problème est que l'installation de ROS est assez "exotique" et très minimale (ex: le script à sourcer est `/usr/local/share/ros-scripts/env.zsh` au lieu de `/opt/ros/hydro/setup.zsh`).
Le `roscore` se lance sans problèmes mais les outils tels que `rosdep` ne sont pas disponibles, ce qui pose des difficultés pour l'installation des programmes du Turtlebot.

Après avoir compilé et installé rosdep depuis ses sources, il s'est avéré que celui ci ne reconnaissait pas la distribution utilisée et ne sait pas où placer les fichiers installés, ni où trouver les fichiers de conf de ROS, ni quels versions de packages télécharger.

## PC x86-64
Installation très rapide et sans problèmes de ROS et des programmes liés au Turtlebot (~1h30, téléchargements compris) sur un Ubuntu 12.04 64bit.

Une carte basée sur un processeur d'architecture x86-64 type Edison ou Galileo pourrait remplacer le Beaglebone Black car ils utilisent les mêmes packages que le PC utilisé dans notre cas.

-----------------------------------------------------------------------------

# ROS Nodes

## `itb_main`
`itb_main` est le listener qui va permettre au robot d'effectuer sa mission. Il est composée d'une classe de contrôle, qui contient toutes les fonctions et variables nécessaires au traitement de base de la mission, de diverses fonctions traitant les callbacks auxquels le programme a souscrit, d'une fonction de traitement approfondi de l'image reçue par la kinect pour détecter la cible, ainsi que d'un point d'entrée, qui veille à lancer les fonctions dans le bon ordre.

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

# Structure du programme

----------------------------------------------
## Classe `Controller`

C'est le centre de décision du Turtlebot.
Elle fournit également certaines fonctions pratiques pour faire parler le bot.
La classe contient également l'état de chaque capteur, qui sont mis à jour grâce aux fonctions callback décrites ci dessous.

----------------------------------------------
## `main()`

La fonction main() est le point d'entrée du programme. Elle commence par une phase d'initialisation, avec souscription aux capteurs (Bumper, Boutons, Cliff et la caméra RGB de la kinect) : 
``` cpp
// Subscribe to sensors
sub_bumper = node->subscribe("/mobile_base/events/bumper", 1000, bumperCallback); // Topic bumper
sub_button = node->subscribe("/mobile_base/events/button", 1000, buttonCallback); // Topic button
sub_cliff = node->subscribe("/mobile_base/events/cliff", 1000, cliffCallback); // Topic cliff
sub_img = node->subscribe("/camera/rgb/image_color", 1, imgCallback); // Topic Kinect RGB camera stream
```
et publications (Vitesse, Leds et le shell local) : 
``` cpp
// Publish variables
pub_velocity = node->advertise<geometry_msgs::Twist>("/mobile_base/commands/velocity", 1000); // Topic speed
pub_led1 = node->advertise<kobuki_msgs::Led>("/mobile_base/commands/led1", 1000); // Topic led1
pub_led2 = node->advertise<kobuki_msgs::Led>("/mobile_base/commands/led2", 1000); // Topic led2
pub_shellcmd = node->advertise<std_msgs::String>("itb_shellcmd_topic", 1000); // Topic to send command directly into the robot's shell
```
Un controlleur est ensuite créé, puis le processus de traitement avec capture des images est lancé, en boucle car c'est un programme temps réel.

----------------------------------------------
## xxxCallback

Fonctions de traitement des événements du Turtlebot.
Elles sont appelées car le node a souscrit aux événements générés par la base Kobuki et la Kinect.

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

Lors de la démonstration, le robot a globalement fonctionné comme attendu, détectant la cible via la kinect, essayant de la suivre en tournant si nécessaire, mais sans oublier sa propre sécurité (marche arrière en cas de gouffre ou de rencontre avec un mur). Il a (beaucoup) communiqué avec l'auditoire, précisant bien ce qui lui arrivait en permanence.

Un axe de développement est la détection des cercles, car elle n'était pas encore parfaite. Le Turtlebot avait tendance a mal détecter la cible, et générait même parfois des faux-positifs. Cependant il s'en est plutôt bien sorti, comparé aux délais alloués pour le projet