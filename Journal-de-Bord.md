## 12/09/2018

- mise en place du repository GIT sur github.
- mise en place du Wiki.
- listage des différents outils et technologies qui seront utilisés dans le projet.
- création d'un premier modèle de dessin pour la carte.

- recherche sur quelque points technique :
    - le repérage de rotation.
    - la reconnaissance de formes sur openCV.

## 13/09/2018

- tentative de mise en place des environnements de développement pour windows et macOS.
- mise en place d'environnement de développement pour linux.
- création de l'image modèle pour la carte.

## 14/09/2018

- utilisation de la caméra via openCV.
- détection de bords avec méthode de Canny.
- début de détection de formes.

## 17/09/2018

- mise en place des environnements de développement pour windows et macOS.
- début de la mise en place du calcul de l'homographie.

## 18/09/2018

- mise en place de l'homographie.
- créations de méthodes de détection de sommets et de lignes.
- tentative d'amélioration de la détection de formes via méthode "erode/inflate".

## 21/09/2018

- amélioration de l'homographie.
- tentative de détection des coins de la zone de jeux via couleurs.

## 09/10/2018

- découpage de la zone de jeu de la feuille pendant l'initialisation.
- amélioration de la détection des bords, les quatres formes utilisé (carré, pentagone, hexagone, triangle) sont maintenant quatre carrés.
- amélioration de la détection des murs de la zone de jeu via Canny.


## 15/10/2018

- début d'utilisation de GLFW et de GL, initialisation de GLFW et dessin dans une fenêtre.
- mise en place d'une touche de reset, touche "r".
- mise en place d'une touche de lancer d'initialisation, touche "espace".
- début d'intégration de détection de murs et zone de jeu avec homographie.


## 17/10/2018

- début de dessin de "Mat" OpenCV dans une fenêtre GL.
- Test de dessin de "Mat" avec un Échiquier.


## 19/10/2018

- Création de Textures GL via Matrices "Mat" d'OpenCV.
- Test de dessin de d'un Échiquier avec texture.
- Fonction pour redimensionner la fenêtre GL. 
- Rangement des fonctions pour openGL dans les fichiers GL.hpp et GL.cpp.


## 22/10/2018

(code pas encore mis sur github)
- Détection des points de départ et d'arrivé.
- Masquage des points de départ et d'arrivé pour la détection des murs du labyrinthe.
- Début de représentation des murs sur fenêtre GL.

## 05/11/2018

- Détection des points de départ et d'arrivé.
- Masquage des points de départ et d'arrivé pour la détection des murs du labyrinthe.
- Début de représentation des murs sur fenêtre GL.
- Inclusion de Box2D et début de codes.

## 06/11/2018

- Élagage du code source pour une meilleur lisibilité/compréhension.

## 12/11/2018

- Affichage complet du labyrinthe (sol, murs, point de départ & d'arrivé) avec OpenGL.
- recherche d'un moteur physique 3D (proposé : bullet https://github.com/bulletphysics/bullet3). 

## 19/11/2018

- Mise en place de lumière avec OpenGL.
- Tentative de compilation et exécution pour Bullet3D (Échec).
- recherche d'un autre moteur physique 3D (nouvelle proposition : React Physics 3D https://www.reactphysics3d.com/).
- recherche sur le calibrage caméra avec OpenCV pour calculer la matrice de rotation du labyrinthe.


## 26/11/2018

- Tentative de compilation et exécution pour React Physics 3D(Échec).
- début de code pour le calibrage caméra avec OpenCV pour calculer la matrice de rotation du labyrinthe.

## 06/12/2018

- Compilation et exécution avec succès de la librairie Bullet3D.
- Calibrage de la caméra avec OpenCV.
- Utilisation de la matrice de calibrage caméra avec la matrice d'homographie pour calculer la matrice de rotation.
- Rotation du labyrinthe sur GL via la matrice de rotation.
