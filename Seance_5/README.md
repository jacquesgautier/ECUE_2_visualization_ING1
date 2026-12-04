# Visualisations de données avec RawGraphs

Le but de cet exercice est d'illustrer plusieurs concepts vus en cours sur la visualisation de données non-spatiales, au moyen de Rawgraphs.

## Présentation de rawgraphs

[Rawgraphs](https://www.rawgraphs.io) est une interface web opensource permettant de produire différentes types de diagramme, sans compétences informatique. L'interface permet de téléverser ses données, de choisir entre plusieurs types de représentations, de modifier leurs paramètres, et d'exporter le diagramme produit sous différents formats. Il est également possible d'implémenter ses propres types de diagrammes. permet de choisir entre plusieurs approches pour re

![Alternative text](img/rawgraphs.PNG "Différents diagrammes disponibles sur Rawgraphs")

## Visualiser une distribution statistique 


### Visualiser une distribution statistique pour un jeu de données peu conséquent

Téléchargez le jeu de données [suivant](data/deputes-active.csv), relatif aux [statistiques des députés actifs de l'assemblée nationale](https://www.data.gouv.fr/datasets/deputes-actifs-de-lassemblee-nationale-informations-et-statistiques), et importez le dans rawgraphs.

Representez les données selon le pourcentage de participation des députés aux scrutins de l'assemblée, au moyen d'un beeswarm plot. 

*Au moyen de quel canal visuel allez-vous représenter l'information?*

Au moyen de deux autres canaux visuels, ajoutez dans le même diagramme l'information sur l'ancienneté des députés, à travers le nombre de mandats.

*Quelle structure pouvez-vous voir dans ce diagramme?*

*La co-visualisation de ces deux informations (participation et nombre de mandats) au moyen des trois canaux visuels utilisés vous parait-elle la plus pertinente? Pourquoi?*

Représentez les mêmes informations dans un scatterplot (buble plot dans rawgraphs).

*Cette représentation vous parait-elle adaptée? pourquoi?*

Utilisez de nouveau un beeswarm plot, et cherchez un moyen d'utiliser le canal visuel que nous cherchions à exploiter dans avec le scatterplot.

*Que pensez-vous de cette représentation? Quelle opération sur les données vous semble nécessaire?*

### Visualiser une distribution statistique pour un jeu de données massif

Téléchargez le jeu de données [suivant](data/small_trains.csv), relatif aux lignes de train par gare de départ, arrivée, mois et année.

Représentez les données selon le nombre de trajets par ligne (total_num_trip) au moyen d'un beeswarm. 

*Qu'obtenez vous?*

Représentez les données selon le nombre de trajets par ligne (total_num_trip) au moyen d'un boxplot. 

*Que représente le diagramme obtenu? Interprétez le.*

Représentez les données selon le nombre de trajets par ligne (total_num_trip) au moyen d'un violin plot. 

*Quelle différence voyez-vous au niveau de la distributio des données? En lisant la description du violing plot, expliquez d'où vient cette différence. Explorez les paramètres du diagramme pour avoir une représentation plus fidèle à la distribution des données.*

Essayez de représenter la distribution selon le service de la ligne.

### Visualiser une distribution statistique selon différentes variables.

Téléchargez le jeu de données [suivant](data/cars.csv), relatif à des caractéristiques de voitures de 1970 à 1982.

Représentez les données en fonction de la consommation de carburant et de l'acceleration du véhicule au moyen d'un beeswarm, en utilisant deux canaux visuels. 

*Arrivez-vous à identifier une corrélation?*

Représentez les mêmes données au moyen d'un scatterplot (buble plot).

*Arrivez-vous à identifier une corrélation? Qu'interpretez-vous?*

*Pouvez-vous identifiez où sont localisé le plus d'individus du jeu de donnée?*

Représentez les mêmes données au moyen d'un contour plot, et en utilisant un carroyage héxagonal.

*Qu'interpretez-vous?*

A l'aide d'un scatterplot ou d'un beeswarm plot, représentez les mêmes données, mais en y ajoutant les informations sur le poid du vehicule et son origine, au moyen de deux canaux visuels supplémentaires.

*Le diagramme vous parait-t'il lisible?*

En utilisant les mêmes diagrammes, utilisez une juxtaposition de représentations pour représenter une des variables représentées.

*Quelle variable va être représentée au travers de la juxtaposition de représentations?*

Au moyen d'un parallel coordinates chart, représentez les différentes caractérisques des véhicules du jeu de données, selon leur origine.

*Qu'interpretez-vous?*

### Visualiser une distribution statistique selon différentes catégories.

bar chart


## Visualiser une évolution

Téléchargez le jeu de données [suivant](data/temperature_moyenne_paris.csv), relatif aux températures moyennes annuelles à Paris.

Utilisez deux types de diagrammes pour représenter l'évolution temporelle de la température moyenne.

*Quels diagrammes allez-vous utiliser? Pour l'une des deux options, comment pourrait-on modifier l'échelle pour mettre plus en valeur l'évolution de la température?*

Téléchargez le jeu de données [suivant](data/temp_paris.csv), relatif aux températures moyennes journalières à Paris, de fin 1944 à fin 1945.

Représentez l'évolution temporelle de la température, au moyen de l'option évoquée dans la dernière question. Au moyen de la couleur, mettez en valeur quand la température est en dessous ou au dessus de 15°.

*Quelle échelle de couleur allez-vous utiliser?*

Téléchargez le jeu de données [suivant](data/foreign_residents_milan.csv), relatif aux résidents étrangers à Milan.

Représentez l'évolution du nombre de résidents étrangers à Milan, selon les pays d'origine, au moyen de deux approches différentes, de manière à comparer le nombre de résidents par pays, et de voir l'évolution globale.

*Quels diagrammes allez-vous utiliser?*

### Visualiser des hiérarchies

dendogram
faire les especes

treemap et sunburst

faire celui là, avec la life expectency 
https://plotly.com/python/sunburst-charts/

### Visualiser des réseaux

les miserables, à mettre en chord, en uilisant la couleur pour zoomer sur les personnage principaux

les trains, à mettre en arc, en utilisant la couleur pour les gares parisienne
puis en matrice, avec la somme des trips

puis le sankey, à voir



