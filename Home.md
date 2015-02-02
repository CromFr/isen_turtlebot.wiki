# Projet Turtlebot
> Gaetan LAMOUR, Adrien JEANNEROT, Thibaut CHARLES

-----------------------------------------------------------------------------

# But
TODO

-----------------------------------------------------------------------------

# Installation ROS
TODO

## Beaglebone ARM
TODO

## PC x86
TODO

-----------------------------------------------------------------------------

# Nodes
TODO

## `itb_main`
TODO

## `itb_shellcmd`
TODO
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
TODO

### cliffCallback
TODO

### bumperCallback
TODO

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