# Rapport final
>Note : ce notebook est moche parceque je l'ai écrit sur LaTeX dans le but de l'exporter comme *.pdf (il est disponible dans le dossier zippé sur OneDrive). Vu qu'il faut ajouter le rapport en *.md, je l'ai simplement exporté sous se format sans prendre plus de temps de modifier la mise en page! 

>Pour les prochaines années je trouve que ça serait cool d'avoir une marche à suivre claire dès le départ (ça fait une semaine que j'ai finit le travail mais à chaque fois il y a une nouvelle info qui me force à changer des trucs dans tous les sens!) 

>Bonne lecture!
## Introduction

Les quartiers riches sont souvent associés à des parcs et des espaces
verts tandis que les quartiers plus populaires sont souvent vu comme
plus bétonés. Ce travail cherchera à évaluer si cet apriori est fondé et
s'il est possible de prédire le taux de canopée d'un quartier à partir
de sa structure socio-économique (revenu par personne/couple marié,
disponibilité en espaces verts, pourcentage d'étrangers, etc.) ainsi que
sa structure spatiale (densité du bati, taux d'imperméabilisation des
sols, etc.).

Je vais essayer de créer un modèle simple dans le but de chercher à
savoir s'il est possible de prédire la couverture arborée en fonction de
différentes informations sur la structure spatiale et socio-économique
de la ville de Genève.

Je vais également essayer de savoir si ce sont les structures spatiales
(densité du bati et le taux d'urbanisation) ou plutôt la structure
socio-économique (revenu et pourcentage d'étrangers) qui influencent la
répartition de la canopée dans la ville.

Ce court rapport présente les résultats obtenus grâce à l'analyse faite
dans le notebook maître disponible à [cette adresse
OneDrive](https://unils-my.sharepoint.com/:f:/g/personal/wassily_hofer_unil_ch/IgAcFK4mWfjSQq4DaMDdSBubASo9zu5Cc0NWESyflItZU_U?e=HjyZey)
et sur mon [site
GitHub](https://washof.github.io/portfolio/content/mon-projet/).

## Méthode d'analyse

### Géodonnées

Les données utilisées dans ce travail proviennent d'une part du [Système
d'information du territoire à Genève](https://sitg.ge.ch/) pour les
données spatialisées et de
l'[OCSTAT](https://statistique.ge.ch/domaines/apercu.asp?dom=20_02) pour
les données de revenu et fortune (non utilisées). Toutes les données
suivent le découpage des sous-secteurs statistiques du canton et sont
sous forme vectorielle (Polygones). La source est disponibles en fin de
ce document.

### Traitement des données brutes

Dans un premier temps, j'ai modifié manuellement les données issues des
différents fournisseurs, pour avoir un champ unique pour comparer les
différents jeux de données. Bien qu'elles soient mises à disposition par
le même fournisseur, il était très compliqué d'avoir des noms
consistants (majuscules, espaces, accents...).

J'ai également regroupé les jeux de données (tabulaires et géospatiaux)
dans un même fichier geopackage pour plus de facilité dans le
traitement.

### Chaîne de géotraitement

Dans un second temps, j'ai fait les calculs nécessaires à ma
modélisation puis j'ai agrégé toutes les informations qui me seraient
utiles dans un tableau d'analyse unique (`input_canopee`). Je présente
ici un résumé en buletpoints; la chaine et toutes ces étapes sont
disponibles dans [le notebook
maitre](https://washof.github.io/portfolio/content/mon-projet/).

- sélection des secteurs de la ville de Genève

- jointure spatiale et intersection entre les secteurs et presque toutes
  les autres couches (espace public, canopée et agglo).

- calcul de la distance entre les secteurs et le lac

- calcul du taux d'étrangers par secteur

- intersection entre les bâtiments et les secteurs de la ville, puis
  calcul de la densité du bati

- merge de toutes les couches construites ci-dessus (6 couches)

### Modèle de régression

J'ai entrainé deux modèles de régression différents sur un jeu
d'entrainement et j'ai ensuite comparés leur scores sur un jeu de test
(30% du jeu). Le premier modèle est une régression Ordinary Least
Squares (OLS) et le second un forêt aléatoire (RandomForestRegressor).
Les deux sont issus de la librairie `Scikit-learn`.

::: {#tab:result-train}
   Modèle   $R^{2} entrainement$   $R^{2} test$   $MAE$   $RMSE$
  -------- ---------------------- -------------- ------- --------
    OLS            0.713              0.537       7.38     8.70
     RF            0.929              0.697       5.63     7.04

  : Résultat des deux modèles entrainés.
:::

Comme on peut en déduire des résultats de la
Table [1](#tab:result-train){reference-type="ref"
reference="tab:result-train"}, j'ai choisi le modèle de forêt aléatoire,
avec 300 arbres d'une profondeur maximale 5. Je l'ai ensuite entrainé
sur l'ensemble des données (jeu d'entrainement, de test et les quelques
secteurs mis de côté auparavent car ils contenaient des valeurs
manquantes, qui ne sont pas gérées par le modèle OLS de sklearn.

## Résultats

Les prédictions du modèle suivent de proche la distribution de la
canopée dans la ville de Genève. On peut bien comparer ceci sur la
Figure [1](#fig:comparaison){reference-type="ref"
reference="fig:comparaison"}. Une carte des prédictions au format A4 est
diponible dans les annexes (également disponible dans le fichier \*.ZIP
à [télécharger depuis
OneDrive](https://unils-my.sharepoint.com/:f:/g/personal/wassily_hofer_unil_ch/IgAcFK4mWfjSQq4DaMDdSBubASo9zu5Cc0NWESyflItZU_U?e=HjyZey)
au format \*.pdf)

<figure id="fig:comparaison" data-latex-placement="H">
<img src="./img/carte_comparaisons.png" />
<figcaption><span id="fig:comparaison"
data-label="fig:comparaison"></span>Carte de prédiction de la canopée et
répartition réelle.</figcaption>
</figure>

Ces résultats, bien que satisfaisants, sont a prendre avec des pincettes
: la distribution des résidus
(Figure [2](#fig:residus){reference-type="ref" reference="fig:residus"})
est relativement inhomogène, sans laisser transparaitre une logique
claire sur un potentiel biais du modèle de régression. On voit qu'une
partie des secteurs est très bien prédite et que la précision diminue
avec la distance au lac (un secteur proche du lac sera généralement
mieux prédit qu'un secteur périphérique), sans que cela ne soit la
norme. Les secteurs coloriés en rouge montrent une sur-estimation de la
canopée tandis que les bleus sont témoins d'une sous-estimation par le
modèle.

Il est toutefois intéressant de noter que le résidu moyen est de
seulement ±2.9%.

Il en est de même pour l'intervalle de prédiction des résultats. En
effet, il est proche de 25% (-14.05 à +11.61% autour de chaque
prédiction). Ceci pourait toutefois être du à la méthodologie utilisée
pour calculer cet intervalle : j'ai calculé les résidus à partir des
scores oob (Out Of Bag) issus du bootstrap intégré au
`RandomForestRegressor` de scikit-learn, n'ayant pas de meilleure
alternative à disposition (scikit-learn de fournit pas de méthode
intégrée pour calculer ces scores, à l'inverse de `statsmodels`). J'ai
calculé cet intervalle dans le but de déterminer la précision des
prédictions individuelles obtenues.

<figure id="fig:residus" data-latex-placement="H">
<img src="./img/residus.png" style="width:60.0%" />
<figcaption><span id="fig:residus"
data-label="fig:residus"></span>Distribution des résidus.</figcaption>
</figure>

## Conclusion

La visualisation des résultats permet de voir qu'il existe une disparité
quant à la couverture de canopée dans la ville de Genève. Le taux de
couverture augmente avec la distance au lac. De plus, la matrice de
corrélation indique un lien fort entre la densité du bati (ce qui n'est
pas surprenant; r=0.77) et le pourcentage d'étrangers habitant dans le
secteur (r=0.44). Le taux d'urbanisation n'influence étonnament que peu
la canopée, de même que le revenu et le nombre de parcs et espaces
verts.

Le fait que la couverture arborée soit fortement influencée par le
pourcentage d'étrangers ([définit selon
l'OCSTAT](https://statistique.ge.ch/domaines/01/01_01/methodologie.asp#4)
comme toutes les personnes vivant dans le canton et n'ayant pas la
nationalité suisse) montre que la distribution n'est pas aléatoire et
qu'il y a une structure sociale (et dans une moindre mesure économique)
sous-jacente.

La réponse à la question de recherche est donc mitigée. Il est possible
de prédire la couverture arborée à partir des prédicteurs choisis (avec
une valeur de R² élevée), mais avec un fort intervalle de prédiction.
C'est également le cas pour les variables les plus influentes : la
densité du bati a une influence énorme alors que le taux d'urbanisation
n'est que très peu corrélé et c'est le pourcentage d'étrangers qui
influence plus la prédiction que le revenu. On ne peut donc par retenir
une hypothèse plus qu'une autre.

La méthode d'analyse n'était pas la plus pertinente. J'ai choisi de
modifier ma question de recherche et mes hypothèses en cours de route,
après avoir vu que je ne pourrai pas tirer de conclusion satisfaisantes
en essayant de modéliser le revenu à partir des autres variables. En
effet j'obtenais un R² d'entrainement autour de 0.1 et même négatif pour
le test. Il faudrait également plus pousser l'analyse de la pertinance
des résultats, avec des test supplémentaires (intervalles de confiance
sur le R² par exemple). Il existe très certainement une manière de
rendre ces résultats plus significatifs sans changer trop le modèle.

## Références

La liste complète des références pour les données est disponible dans la
première partie du [notebook
maitre](https://washof.github.io/portfolio/content/mon-projet/). Les
sources principales sont:

- [SITG](sitg.ge.ch)

- [OCSTAT](statistique.ge.ch) (Office Cantonal de la Statistique du
  canton de Genève

- Le [livre
  numérique](https://gse-unil.github.io/2026_Geoinformatique_II) du
  cours de Géoinformatique II

- swisstopo

Le notebook dans lequel tout ce travail a été fait est disponible à
[l'adresse GitHub
suivante](https://washof.github.io/portfolio/content/mon-projet/).

L'ensemble des données utiles à cette analyse est disponible sur
[OneDrive](https://unils-my.sharepoint.com/:f:/g/personal/wassily_hofer_unil_ch/IgAcFK4mWfjSQq4DaMDdSBubASo9zu5Cc0NWESyflItZU_U?e=HjyZey).

## Annexes

<figure id="fig:schema" data-latex-placement="H">
<img src="./img/schema_final.png" style="width:55.0%" />
<figcaption><span id="fig:schema" data-label="fig:schema"></span>Schéma
de prétraitement.</figcaption>
</figure>
<figure id="fig:schema" data-latex-placement="H">
<img src="./img/carte_prediction_whofer.png" style="width:100.0%" />
<figcaption><span id="fig:schema" data-label="fig:schema"></span>Schéma
de prétraitement.</figcaption>
</figure>