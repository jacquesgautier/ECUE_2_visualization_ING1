# Cartes thématiques avec QGIS

## QGIS

QGIS est un logiciel SIG (système d'information géographique), centré d'abord sur la gestion et le traitement de données géospatiales. Il peut cependant être utilisé pour effectuer des tâches de cartographie. QGIS permet ainsi :
- de mettre en forme, rassembler et sélectionner des données à représenter
- de choisir une projection
- de définir une symbologie, selon différentes modalités (choix d'échelles de couleur, utilisation de symboles proportionnels, de la forme ou du figuré des symboles, ...)
- de créer une première ébauche de document cartographique (incluant carte, légende, échelle, ...) pour une diffusion (et notamment une impression papier)

En cartographie éditoriale, QGIS (ou un autre SIG) est souvent utilisé pour effectuer ces premiers travaux. La finalisation de la carte s'effectue alors au moyen d'un logiciel de DAO (dessin assisté par ordinateur), comme Adobe Illustrator.

Outre la cartographie 2D, QGIS intègre également des outils permettant d'effectuer de la visualisation 3D.

## Objectifs de l'exercice.

Le but de l'exercice est de produire différentes cartes thématiques, sur la distribution de données épidémiologiques dans l'est de Paris.

Les données en question ont été produites dans le cadre du projet [ICI](https://x-ngilet.gitlabpages.inria.fr/html_covici/index.html), visant à simuler des phénomènes épidémiologiques, en générant des populations synthétiques de cas d'infection au moyen de modèles multi-agents. Le modèle produit permet de générer des populations synthétiques de cas d'infection pour différents scénarios (confinement total, fermeture globale des écoles, fermeture ciblée des écoles, etc).

Les données que vous manipulerez correspondent aux cas d'infection simulés pour les arrondissements de l'est parisien (10ème, 11ème, 12ème, 19ème, 20ème). Chaque cas est un événement spatio-temporel, les informations pour chaque cas étant la localisation et le jour de l'infection. 

Vous pouvez téléchargez ces données à cet [emplacement](data/epidemie_paris_est.csv).

## Afficher des données CSV dans QGIS

### Données géospatiales au format CSV

Un fichier CSV (Comma-separated values) est un fichier texte représentant des données tabulaires, où chaque ligne du fichier représente un individu du tableau (sauf la première ligne représentant l'entête du tableau avec les noms de chaque champ), et où la limite entre les valeurs de chaque champ est défini par un séparateur (originellement une virgule, mais d'autres charactères peuvent être utilisés).

Des fichiers CSV peuvent être utilisés pour stocker des données géospatiales:
- soit en définissant deux colonnes du tableau pour représenter les coordonnées d'une géométrie ponctuelle
- soit en définissant une colonne du tableau stockant la géométrie de chaque individu au format WKT (Well Known Text)

Les données sous format CSV peuvent être explorées sous excel, ou sur un notepad (notepad++)

### Importer des données CSV dans QGIS

QGIS permet d'importer des données au format CSV, au moyen de l'outil "Ajouter une couche de Texte Délimité".

Importez le jeux de données des cas synthétiques. Choisissez les paramètres correspondants pour la géométrie contenue dans les données.

![Alternative text](img/add_csv_2.png "Ajout d'un CSV dans QGIS")

![Alternative text](img/add_csv_1.png "Ajout d'un CSV dans QGIS")

Ouvrez la table d'attributs de la couche affichée (clic droit sur la couche correspondante dans l'onglet de gauche).

*Combien de cas sont présents?*

La représentation actuelle n'est pas interprétable: la densité de points est trop forte, on ne peut pas voir où la distribution de cas est la plus importante.
Il faut donc réduire la compléxité visuelle, par exemple en agrégeant les données.

Dans un premier temps, nous allons utiliser un découpage administratif pour agréger nos données relatives aux cas synthétiques, puis les représenter pour chaque entité de ce découpage administratif, par une carte en symboles proportionnels ou une carte choroplèthe.

## Représentation selon les arrondissements

La carte en symboles proportionnels ou la carte choroplèthe va nous permettre de représenter, pour chaque entité du découpage administratif, une métrique issue de l'agrégation des cas présents dans cette entité. Dans notre cas de figure, cette métrique est le nombre de cas dans une entité, mais dans d'autres situation, nous pourrions calculer la médiane, la moyenne, ... d'un attribut.

Les données relatives au cas ne sont pas agrégées comme un tout: les cas sont groupés selon leur appartenance à une région spatiale, puis agrégés région par région.
Pour effectuer cette catégorisation groupe par groupe, nous utilisons une jointure spatiale.

### Jointure spatiale et agrégation.

Une jointure spatiale consiste à associer les entités (et leurs attributs) de deux couches, en fonction de la position relative de leurs géométries plutôt que par rapport à un attribut servant de clé.

Plusieurs outils de QGIS permettent de faire des jointures spatiales. Dans notre cas, nous utiliserons l'outil *joindre les attributs par localisation (résumé)*, qui permet de joindre à une entité d'une première couche, l'ensemble des entités d'une seconde couche respectant un prédicat (intersecte, à l'intérieur de, etc), et d'en faire un résumé statistique renseigné dans les attributs de la couche resultante. La couche résultante contient donc autant, ou moins, d'entités que la couche 1.

Cherchez l'outil au moyen du menu traitement (ouvrez le menu au moyen de l'icône rouage dans la barre d'outil en haut de l'interface). Dans la barre de recherche du menu, utilisez les mots-clés "spatial join".

Importez le jeu de données [suivant](data/Paris_arrondissements.gpkg), relatifs aux arrondissement de Paris.

*Que remarquez-vous par rapport à la géométrie de Paris? Que devez-vous faire pour corriger cela? Faites le.*

Pour améliorer les performances de l'outil de jointure, il est nécessaire de créer un index spatial pour chaque couche (cas et arrondissements).
Pour créer un index spatial sur notre couche de cas, il faut d'abord exporter ces données en géopackage. Pour cela faite un clic droit sur la couche dans le menu à gauche, et cliquez sur exporter. Choisissez le format geopackage. Profitez-en pour changer le système de coordonnées pour RGF93.

Puis, pour créer un index spatial, utilisez l'outil *créer un index spatial* dans le sous-menu *Data management tools* du menu *vecteur* tout en haut de l'interface.

![Alternative text](img/index.png "Création d'un index spatial").

Utilisez l'outil de jointure présenté plus haut. Le premier paramètre doit être la couche contenant les entités, pour lesquelles des individus d'une autre couche sont agrégés.

Ouvrez la table attributaire de la couche créée.

*Quels nouveaux champs correspondent aux données agrégées?*

### Représentation des données

Dans un premier temps, nous allons limiter la représentation aux arrondissements nous concernant. Utilisez l'outil de sélection (soit par localisation, soit manuel, soit attributaire) pour sélectionner uniquement ces arrondissements. Vous pouvez ensuite créer un nouveau jeu de données à partir de cette sélection (clic-droit sur la couche, exporter, exporter les entités sélecionnées).

Construisez une carte en symboles proportionnels pour représenter le nombre de cas par arrondissement. Pour cela, vous avez deux options. Nous allons choisir la seconde.

#### Première option

- dupliquez la couche.
- utilisez une première couche pour représenter les contours de chaque arrondissement. Ouvrez les propriétés de la couche (via un double-clic ou un clic droit) puis sélectionnez le menu symbologie. Dans le menu de composition du symbole (en haut, voir la figure ci-dessous), sélectionner le symbole 'remplissage simple' et modifiez ses paramètres pour qu'il n'ait pas de couleur de remplissage.

![Alternative text](img/centroid.PNG "Menu de symbologie").

- utilisez une seconde couche pour représenter des symboles proportionnels par arrondissement. Ouvrez le menu de symbologie. Dans le menu de composition du symbole (en haut, voir la figure ci-dessus), modifiez le type de symbole pour "remplissage de centroides". Dans le menu de composition du symbole, sélectionner le symbole 'Symbole simple' et modifiez sa taille de manière à ce qu'elle soit définie par un attribut représentant le nombre de cas (voir la figure ci-dessous). Fixez l'origine de l'échelle graphique à 1 (cas).

![Alternative text](img/symbols_centroid.png "Création de symboles proportionnels").

Vous pouvez renommer chaque couche (clic droit sur la couche dans le menu à gauche et "renommer la couche"), pour mieux vous y retrouver.

#### Seconde option

- Ouvrez le menu de symbologie, et modifier la couleur des polygones, de manière à mettre l'opacité de la couleur de remplissage à 0.
- Sans les propriétés de la couche, allez dans le menu Diagramme. 
- Choisissez un diagramme camembert.
- Cliquez sur "Activer le diagramme"
- Choisissez n'importe quel attribut dans le menu attribut
- Modifiez l'emplacement du symbole, de manière à placer le symbole à l'intérieur du polygone, et pas forcément sur son centroide
- Modifiez la taille de manière à représenter le nombre de cas par la taille

![Alternative text](img/diagramme.PNG "Menu diagramme").

*Dans quel arrondissement l'épidémie semble la plus sévère? la moins sévère?*

Cette première représentation permet de montrer dans quel arrondissement se concentrent le plus de cas.

*Quelle information, qui nous permettrait de mieux identifier dans quel arrondissement l'épidémie est la plus intense, est manquante dans cette carte?*

*Quel élément, présent dans la table attributaire, nous permettrait de calculer cette information manquante?*

Au moyen de la calculatrice de champs (icône en forme de boulier dans la barre d'outils), crééz un nouveau champs contenant cette nouvelle information.

*Comment s'appelle l'opération que vous venez de faire?*

Au lieu de représenter uniquement les contours des arrondissements, représentez cette nouvelle information, simultanément aux cercles proportionnels, au moyen d'une carte choroplèthe. 
Ouvrez le menu de symbologie, et choisissez une représentation graduée (menu déroulant en haut). Choisissez un mode de classification, de manière à ce que chaque arrondissement ait une couleur distincte.

*Dans quel arrondissement l'épidémie semble la plus sévère? la moins sévère?*

## Représentation selon d'autres découpages spatiaux

Importez le jeu de données [suivant](data/Paris_quartiers.gpkg), relatif aux quartiers de Paris, et le jeu de données [suivant](data/Paris_arrondissements_fictifs.gpkg), relatif à une version alternative des arrondissements de Paris, et produisez la même représentation combinant cercles proportionnels et carte choroplèthes. 

Utilisez les mêmes échelles pour les trois cartes, que ce soit pour la taille ou pour la couleur des symboles.
Pour cela, copier/coller le style d'une couche à l'autre (clic droit sur une couche, style, copier/coller le style, toutes les catégories de style).
Conseil: utilisez l'échelle de couleur de la carte des quartiers, et les cercles proportionnels de la carte des arrondissements. Attention à ce que les attributs représentés aient le même nom.

Pour vous aidez à naviguer entre vos différentes couches, groupez les couches relatives aux même cartes (sélection de plusieurs couches dans le menu à gauche, puis clic droit et grouper la sélection).

*Quelles différences voyez-vous entre ces trois cartes, notamment entre la carte des arrondissements et celle des arrondissements alternatifs?*

*A quoi sont dues ces différences? Comment se nomme le concept illustrant ce phénomène?*

## Représentation en carroyage

### Principe

Une représentation en carroyage consiste à représenter des données spatialement agrégées selon une grille régulière, divisée en cellules carrées ou héxagonales le plus souvent. Un symbole associé à chaque cellule (couleur de la cellule, symbole proportionel associé à la cellule) représente une valeur issue de l'agrégation des entités dans la cellule (nombre d'individus, valeur médiane d'un attribut, etc).
Un intérêt de l'utilisation d'un carroyage est de palier au problème rencontré dans la partie précédente. 

### Création d'une grille régulière hexagonale

Utilisez l'outil "Créer une grille" (Figure ci-dessous) pour créer une grille héxagonale, avec des cellules de 200m de hauteur et de largeur, sur l'emprise des arrondissements.

![Alternative text](img/grille_hexa.png "Création d'une grille régulière").

Avant d'effectuer la tâche suivante, créez un index spatial pour la grille régulière.
A l'aide de l'outil de sélection par localisation, sélectionner les cellules de la grille n'intersectant aucun point de notre couche de cas (utilisez le prédicat "est disjoint de").
A l'aide de l'outil de mise à jour, et de l'outil de suppression des éléments sélectionnés, supprimer les cellules n'intersectant aucun point.

![Alternative text](img/outils_creation_grille.PNG "Création d'une grille régulière").

### Agrégation et représentation.

Comptez le nombre de cas dans chaque cellule au moyen d'une jointure.

Représentez le nombre de cas au moyen d'une échelle de couleur. Utilisez une échelle en quantile et la palette de couleur Viridis.
Les cartes carroyées sont parfois difficiles à interpréter du fait de la perte de repères géographiques, portés par des contours d'entités reconnaissables. Pour pallier à ce problème, ajoutez à la représentation les contours des arrondissements.

*Que pouvez-vous identifier de plus par rapport aux symboles en cercles proportionnels des cartes précédentes*

*Que manque-t'il à notre représentation en grille hexagonale pour pouvoir être comparée aux précédentes cartes choroplèthes? Comment pourrions-nous obtenir cette information?*

### Utilisation du carroyage de l'INSEE

Pour contourner le problème vu précédemment sans passer par des traitements trop longs pour cet exercice, nous allons utiliser les données carroyées de l'INSEE (simulaires à celles utilisées dans le premier TP), à la résolution 200 mètres. Vous pouvez téléchargez ce [jeu de données](data/Filosofi_200m.gpkg).

Comptez le nombre de cas dans chaque cellule au moyen d'une jointure, puis calculez l'indicateur manquant à l'étape précédente (utilisez le champ "ind").

Représentez cet indicateur au moyen d'une échelle de couleur, en utilisant une classifcation en quantile.
Utilisez la même classification (utilisez copier/coller le style) sur une carte choroplèthes et quartiers et comparez les deux cartes.

*En considérant la nature des données, pensez-vous que l'indicateur représenté, dans cette carte et dans les autres, est calculé de manière pertinente?*

### Lien échelle-granularité de la représentation

La granularité du découpage spatiale dépend de l'échelle de la représentation.
Une représentation carroyée doit ainsi utiliser une taille de cellule adaptée, voire proposer différentes granularités pour la taille des cellules dans le cas d'une représentation multi-échelle. 
[Exemple](https://eurostat.github.io/gridviz/examples/demos/FR.html?lay=men_house_collective&year=2021&geo=met&label=true&boundary=true&background=true&x=3771080.679486013&y=2846972.3213834297&z=299.4778239463598)

##  Autre méthode d'agrégation

*Quelles autres approches permettent d'agréger les données de cas et de les représenter de manière plus simplifiée?*

*Dans chacun des cas, quelle structure de données visualise-t'on et comment?*

## Création d'un document cartographique

Ouvrir l'outil de mise en page afin de finaliser une carte.

![Alternative text](img/mise_en_page.PNG "Outil de mise en page").

A l'aide du menu à gauche:
- Ajoutez les deux dernières cartes représentant les données selon les quartiers et selon le carroyage de l'INSEE, avec le même code couleur. L'outil "Ajouter une carte" permet de définir un espace graphique dans le document où une carte sera représentée. Pour représenter différentes cartes dans deux emplacements grpahiques différents, utilisez l'outil "Déplacer le contenu de l'objet": celui-ci permet de changer l'emprise, l'échelle, et le contenu de chaque objet "Carte", en se basant sur ce que vous représentez dans l'interface principale de QGIS. Une fois une carte définie avec son contenu, son échelle et son emprise, verrouillé là au moyen des îcones verrous du menu "éléments" à droite.
- Ajoutez une légende au moyen de menu de gauche. Au moyen du sous-menu "Eléments de la légende" dans le menu "Propriétés de l'objet" à droite, sélectionnez uniquement les éléments dont vous avez besoin dans la légende. Modifiez les étiquettes de chaque légende si besoin
- Au moyen du menu de gauche, rajoutez titre, échelle, orientation, source des données, et hauteur.

Exportez la carte en PDF.

![Alternative text](img/interface_mise_en_mage.PNG "Menu de mise en page").


