# Visualisations de données avec RawGraphs

Le but de cet exercice est d'illustrer plusieurs concepts vus en cours sur la visualisation de données non-spatiales, au moyen de Rawgraphs.

## Présentation de rawgraphs

[Rawgraphs](https://www.rawgraphs.io) est une interface web opensource permettant de produire différents types de diagrammes, sans compétences en programmation. L'interface permet de téléverser ses données, de choisir entre plusieurs types de représentations, de modifier leurs paramètres, et d'exporter le diagramme produit sous différents formats. Il est également possible d'implémenter ses propres types de diagrammes. 

![Alternative text](img/rawgraphs.PNG "Différents diagrammes disponibles sur Rawgraphs")

## Visualiser une distribution statistique 

### Visualiser une distribution statistique pour un jeu de données peu conséquent

Téléchargez le jeu de données [suivant](data/deputes-active.csv), relatif aux [statistiques des députés actifs de l’Assemblée Nationale](https://www.data.gouv.fr/datasets/deputes-actifs-de-lassemblee-nationale-informations-et-statistiques), et importez le dans Rawgraphs.

Représentez les données selon le pourcentage de participation des députés aux scrutins de l'Assemblée, au moyen d'un beeswarm plot. 

*Au moyen de quel canal visuel allez-vous représenter l'information ? *

Au moyen de deux autres canaux visuels, ajoutez dans le même diagramme l'information sur l'ancienneté des députés, à travers le nombre de mandats.

*Quelle structure pouvez-vous voir dans ce diagramme ? *

*La co-visualisation de ces deux informations (participation et nombre de mandats) au moyen des trois canaux visuels utilisés vous parait-elle la plus pertinente ? Pourquoi ? *

Représentez les mêmes informations dans un scatterplot (bubble chart dans Rawgraphs).

*Cette représentation vous parait-elle adaptée ? Pourquoi ? *

Utilisez de nouveau un beeswarm plot, et cherchez un moyen d'utiliser le canal visuel que nous cherchions à exploiter avec le scatterplot.

*Que pensez-vous de cette représentation ? Quelle opération sur les données vous semble nécessaire ? *

### Visualiser une distribution statistique pour un jeu de données massif

Téléchargez le jeu de données [suivant](data/small_trains.csv), relatif aux lignes de train par gare de départ, arrivée, mois et année.

Représentez les données selon le nombre de trajets par ligne (*total_num_trip*) au moyen d'un beeswarm. 

*Qu'obtenez-vous ? *

Représentez les données selon le nombre de trajets par ligne (*total_num_trip*) au moyen d'un boxplot. 

*Que représente le diagramme obtenu ? Interprétez-le. *

Représentez les données selon le nombre de trajets par ligne (*total_num_trip*) au moyen d'un violin plot. 

*Quelle différence voyez-vous au niveau de la distribution des données ? En lisant la description du violin plot, expliquez d'où vient cette différence. Explorez les paramètres du diagramme pour avoir une représentation plus fidèle à la distribution des données. *

Essayez de représenter la distribution selon que la ligne soit nationale ou internationale.

### Visualiser une distribution statistique selon différentes variables.

Téléchargez le jeu de données [suivant](data/cars.csv), relatif à des caractéristiques de voitures de 1970 à 1982.

Représentez les données en fonction de la consommation de carburant et de l'accélération du véhicule au moyen d'un beeswarm, en utilisant deux canaux visuels. 

*Arrivez-vous à identifier une corrélation ? *

Représentez les mêmes données au moyen d'un scatterplot (bubble plot).

*Arrivez-vous à identifier une corrélation ? Si oui, pourquoi l'identifiez-vous mieux, ou moins bien, que précédemment ? Qu'interprétez-vous ? *

*Pouvez-vous identifiez où sont localisés le plus d'individus du jeu de données ? *

Représentez les mêmes données au moyen d'un contour plot, et en utilisant un carroyage hexagonal.

*Qu'interprétez-vous ? *

*Selon vous, pourquoi utilise-t ‘on un carroyage hexagonal ? *

*Selon vous, quel serait l'avantage d'un carroyage à mailles carrées ? *

A l'aide d'un scatterplot ou d'un beeswarm plot, représentez les mêmes données, mais en y ajoutant les informations sur le poids du véhicule et son origine, au moyen de deux canaux visuels supplémentaires.

*Le diagramme vous parait-t ‘il lisible ?*

En utilisant les mêmes diagrammes, utilisez une juxtaposition de représentations pour représenter une des variables.

*Quelle variable doit être représentée au travers de la juxtaposition ?*

Au moyen d'un parallel coordinates chart, représentez les différentes caractéristiques des véhicules du jeu de données, selon leur origine. Utilisez un canal visuel pour mettre en valeur une certaine variable du jeu de donnée.

*Quels canaux visuels sont utilisés pour représenter l'information ?*

*Qu'interprétez-vous ?*

### Visualiser une distribution statistique selon différentes catégories.

Téléchargez le jeu de données [suivant](data/perc_genre_parlement.csv), relatif au nombre de parlementaires, femmes et hommes, par pays d'Europe.

Représentez les données de manière à pouvoir comparer, pour chaque pays d'Europe, la proportion de femmes et d'hommes élu.e.s au parlement.

*Quel diagramme allez-vous utiliser ?*

*Quel est le nom de l'approche vous permettant de montrer l'information pour plusieurs pays ? Quelle est la limite de cette approche dans ce cas précis ?*

Téléchargez le jeu de données [suivant](data/us-population-state-age.csv), relatif à la population des états américains par tranche d'âge.

Représentez les données de manière à pouvoir comparer la population des états américains.

*Quel diagramme allez-vous utiliser ?*

Représentez les données de manière à pouvoir comparer la population des états américains, tout en examinant la composition de leur population par tranche d'âge.

*Quel diagramme allez-vous utiliser ?*

*Si vous cherchiez plutôt à comparer l'effectif de chaque tranche d'âge, pour différents états américains, quelles approches utiliseriez-vous ? Quelle serait la limite de cette approche dans ce cas précis*

## Visualiser une évolution

Téléchargez le jeu de données [suivant](data/temperature_moyenne_paris.csv), relatif aux températures moyennes annuelles à Paris.

Utilisez deux types de diagrammes pour représenter l'évolution temporelle de la température moyenne.

*Quels diagrammes allez-vous utiliser ? Pour l'une des deux options, comment pourrait-on modifier l'échelle pour mettre plus en valeur l'évolution de la température ?*

Téléchargez le jeu de données [suivant](data/temp_paris.csv), relatif aux températures moyennes journalières à Paris, de fin 1944 à fin 1945.

Représentez l'évolution temporelle de la température, au moyen de l'option évoquée dans la dernière question. Au moyen de la couleur, mettez en valeur quand la température est en dessous ou au-dessus de 15°.

*Quelle échelle de couleur allez-vous utiliser ?*

Téléchargez le jeu de données [suivant](data/foreign_residents_milan.csv), relatif aux résidents étrangers à Milan.

Représentez l'évolution du nombre de résidents étrangers à Milan, selon les pays d'origine, au moyen de deux approches différentes, de manière à comparer le nombre de résidents par pays, et de voir l'évolution globale.

*Quels diagrammes allez-vous utiliser ?*

## Visualiser des hiérarchies

Téléchargez le jeu de données [suivant](data/oiseaux_IDF.csv), relatif aux espèces d'oiseaux en Île de France.

Représentez la structuration des différentes classes, ordres, familles, genres, espèces, ... indépendamment de la représentativité des différentes espèces dans la région IDF.

*Quel diagramme allez-vous utiliser ?*

*Comment pourrait-on représenter l'effectif de chaque espèce d'oiseaux en IDF, si nous avions la donnée ?*

Téléchargez le jeu de données [suivant](data/pop_pays.csv), relatif à la population et à l'espérance de vie, par pays et par continent.

Représentez la distribution de population, par pays et par continent. Utilisez deux approches.

*Quel diagramme allez-vous utiliser ?*

Dans la même représentation, ajoutez l'information relative à l'espérance de vie.

*Quel canal visuel allez-vous utiliser ? En utilisant quel type d'échelle ?*

## Visualiser des réseaux

Téléchargez le jeu de données [suivant](data/les_mis.csv), relatif aux relations entre personnages du roman Les Misérables de Victor Hugo.

Utilisez un diagramme Chord pour représenter les représentations entre personnages. Organisez le diagramme de manière à mettre en avant les personnages ayant le plus de relations entre eux. Utilisez la couleur pour mettre en valeur les personnages principaux. 

Utilisez à nouveau le jeu de données [suivant](data/small_trains.csv), relatif aux lignes de train.

Utilisez un arc diagram pour représenter les trajets de trains entre gares. Utilisez la couleur pour mettre en valeur les gares parisiennes.

Représentez les mêmes données au moyen d'une matrice origine-destination. 

*Quel canal visuel représente l'intensité des trajets entre chaque gare ?*

*L'utilisation d'un diagramme de Sankey vous parait-elle appropriée ? Pourquoi ?*

*Quels autres approches aurait-on pu utiliser pour représenter ces données ?*

