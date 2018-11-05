# Windows
## Étape 1

Installer Visual Studio 2017
- Langage C++
- paquet Cmake pour visual studio

## Étape 2

Installer toutes les librairies annexes dans la racine du disque dur "C:\"
- OpenCV -> "C:\opencv"

- GLFW -> "C:\glfw"

- Box2D -> "C:\box2d"

## Étape 3

Créer une variable d'environnement
nom : OPENCV_DIR
valeur : C:\opencv\build

Ajouter dans la variable d'environnement "Path"
%OPENCV_DIR%\x64\vc15\bin

## Étape 4

Puller le contenu du github

## Étape 5

Ouvrir le dossier qui contient le contenu puller avec visual studio

## Étape 6

Ajouter la configuration release_64x

## Étape 7

sous visual studio Cmake -> générer

## Étape 8

Vous pouvez compiler & exécuter 