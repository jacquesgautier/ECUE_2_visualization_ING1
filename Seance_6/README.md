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

Définition Jointure spatiale.

Plusieurs outils de QGIS permettent de faire des jointures spatiales. Dans notre cas, nous utiliserons l'outil *joindre les attributs par localisation (résumé)*, qui permet de joindre à une entité d'une première couche, l'ensemble des entités d'une seconde couche respectant un prédicat (intersecte, à l'intérieur de, etc), et d'en faire un résumé statistique renseigné dans les attributs de la couche resultante. La couche résultante contient donc autant, ou moins, d'entités que la couche 1.

Cherchez l'outil au moyen du menu traitement (ouvrez le menu au moyen de l'icône rouage dans la barre d'outil en haut de l'interface). Dans la barre de recherche du menu, utilisez les mots-clés "spatial join".

Importez le jeu de données [suivant](data/Paris_arrondissements.gpkg), relatifs aux arrondissement de Paris.

*Que remarquez-vous par rapport à la géométrie de Paris? Que devez-vous faire pour corriger cela? Faites le.*

Pour améliorer les performances de l'outil de jointure, crééez un index spatial pour chaque couche (cas et arrondissements). Pour cela, utilisez l'outil *créer un index spatial* dans le sous-menu *Data management tools* du menu *vecteur* tout en haut de l'interface.

![Alternative text](img/index.png "Création d'un index spatial").

Utilisez l'outil de jointure présenté plus haut. Le premier paramètre doit être la couche contenant les entités, pour lesquelles des individus d'une autre couche sont agrégés.

Ouvrez la table attributaire de la couche créée.

*Quels nouveaux champs correspondent aux données agrégées?*

### Représentation des données

Dans un premier temps, nous allons limiter la représentation aux arrondissements nous concernant. Utilisez l'outil de sélection (soit par localisation, soit manuel, soit attributaire) pour sélectionner uniquement ces arrondissements. Vous pouvez ensuite créer un nouveau jeu de données à partir de cette sélection (clic-droit sur la couche, exporter, exporter les entités sélecionnées).

Construisez une carte en symboles proportionnels pour représenter le nombre de cas par arrondissement. Pour cela:
- dupliquez la couche.
- utilisez une première couche pour représenter les contours de chaque arrondissement. Ouvrez les propriétés de la couche (via un double-clic ou un clic droit) puis sélectionnez le menu symbologie. Dans le menu de composition du symbole (en haut, voir la figure ci-dessous), sélectionner le symbole 'remplissage simple' et modifiez ses paramètres pour qu'il n'ait pas de couleur de remplissage.

![Alternative text](img/centroid.PNG "Menu de symbologie").

- utilisez une seconde couche pour représenter des symboles proportionnels par arrondissement. Ouvrez le menu de symbologie. Dans le menu de composition du symbole (en haut, voir la figure ci-dessus), modifiez le type de symbole pour "remplissage de centroides". Dans le menu de composition du symbole, sélectionner le symbole 'Symbole simple' et modifiez sa taille de manière à ce qu'elle soit définie par un attribut représentant le nombre de cas (voir la figure ci-dessous). Fixez l'origine de l'échelle graphique à 1 (cas).

![Alternative text](img/symbols_centroid.png "Création de symboles proportionnels").

*Dans quel arrondissement l'épidémie semble la plus sévère? la moins sévère?*

Cette première représentation permet de montrer dans quel arrondissement se concentrent le plus de cas.

*Quelle information, qui nous permettrait de mieux identifier dans quel arrondissement l'épidémie est la plus intense, est manquante dans cette carte?*

*Quel élément, présent dans la table attributaire, nous permettrait de calculer cette information manquante?*

Au moyen de la calculatrice de champs (icône en forme de boulier dans la barre d'outils), crééz un nouveau champs contenant cette nouvelle information.

*Comment s'appelle l'opération que vous venez de faire?*

Au lieu de représenter uniquement les contours des arrondissements, représentez cette nouvelle information, simultanément aux cercles proportionnels, au moyen d'une carte choroplèthe. 
Ouvrez le menu de symbologie, et choisissez une représentation graduée (menu déroulant en haut). Choisissez un mode de classification, de manière à ce que chaque arrondissement ait une couleur distincte.

*Dans quel arrondissement l'épidémie semble la plus sévère? la moins sévère?*

## Représentation selon les quartiers

Importez le jeu de données [suivant](data/Paris_quartiers.gpkg), relatifs aux quartiers de Paris, et produisez la même représentation combinant cercles proportionnels et carte choroplèthes. Utilisez les mêmes échelles, que pour la précédente carte, que ce soit pour la taille ou la couleur des symboles.

*Quelles différences voyez-vous entre ces deux cartes?*

*A quoi est due cette différence? Comment se nomme le concept illustrant ce phénomène?*

## Représentation en carroyage

### Principe

Qu'est ce que c'est le carroyage, 
les différents types de carroyage

### Création d'une grille régulière hexagonale

Génération; choix de la granularité
sélection et découpage

### Jointure spatiale et agrégation.

jointure

qu'est ce qu'on voit dans la table

### Représentation

couleur pour représenter le nombre de cas
dire que ça passe en carto de représenter une densité par de la couleur, et ici, on est équivalent vu que les cellule ont la même surface

Qu'est ce qu'on voit

qu'est ce qu'il manque: les données ne sont pas normalisées: 
comment on pourrait faire? => a l'oral, calcul de la population selon les iris

### Utilisation du carroyage de l'INSEE

présentation de la données

jointure

représentation couleur (nb de cas par hab). Voir taille (pour nombre de cas) et couleur pour nb de cas pas hab

qu'est ce qu'on voit

en quoi c'est pas top: les gens sont comptabilisés où ils habitent: les cas sont représentés où ils sont contractés

### Adaptation selon l'échelle

montrer juste l'exemple de gridviz

## Agrégation de données par interpolation: carte de chaleur.

Le principe

créer une carte de chaleur

*qu'est ce qui est véritablement représenté ici par de la couleur?*

## Autres questions

Quelle autre forme d'agrégation

Comment représenter la composante temporelle?

## Création d'un document cartographique

Ouvrir l'outil de mise en page

rajouter carte, légende, échelle , orientation, titre, source, auteur




