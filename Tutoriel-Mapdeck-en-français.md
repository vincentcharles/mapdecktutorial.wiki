#  **Tutoriel Mapdeck** [![Build Status]
Ce turoriel a pour but de créer une carte interactive via les packages [mapdeck](https://github.com/SymbolixAU/mapdeck), [sf](https://github.com/r-spatial/sf) et [tidyverse](https://github.com/tidyverse/tidyverse).

Le but de ce tutoriel est de passer par les mêmes étapes que l'on peut rencontrer lors d'une création de carte via un SIG (système d'information géographique). C'est pourquoi certaines étapes ne vous seront pas forcement utiles (nettoyage de données, reprojection, jointures). Pour créer une carte rapidement avec mapdeck vous pouvez suivre le [tutoriel officiel](https://github.com/SymbolixAU/mapdeck). 

## Sommaire 

### 1) Contexte
* Qu'est ce que mapdeck ? 
* Qu'est ce que mapbox ?
* Qu'est ce que deck.gl ?
* Contexte de la carte

### 2) Etape données

* Télécharger les données + token mapbox
* Normalisation des données
* Reprojection des données
* Nettoyage des données
* Jointures des données

### 3) Etape cartographique

* Réglages mapbox
* Réglages mapdeck

## 1) Contexte

### Qu'est ce que mapdeck ? 

Mapdeck est un package R développé par [SymbolixAU](https://github.com/SymbolixAU) qui permet de créer des cartes interactives avec effet 3D, via les biliothèques JavaScripts Mapbox GL et Deck.GL   

###  Qu'est ce que mapbox ?

Mapbox est une plateforme de cartographie en ligne pour mobile et applications web. 
* [https://www.mapbox.com/about/](https://www.mapbox.com/about/)

###  Qu'est ce que deck.gl ?

Deck.gl est un framework WebGL conçu pour l'analyse et la visualisation de jeux de données massifs.
* [http://deck.gl/#/](http://deck.gl/#/)

### Contexte de la carte

La carte que nous allons reproduire dans ce tutoriel est celle de la répartition des cultures agricoles par commune en France métropolitaine hors Corse. 

## 2) Etape données

### Télécharger les données + token mapbox

Pour utiliser mapdeck il faut obtenir un token mapbox (jeton d'accès), disponible gratuitement [ici](https://docs.mapbox.com/help/how-mapbox-works/access-tokens/).

Les données sont issues du site de l'[Agreste](http://agreste.agriculture.gouv.fr/), le service de la statistique et de la prospective du Ministère de l'Agriculture. 
