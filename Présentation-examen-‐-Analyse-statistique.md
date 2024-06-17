# Analyse statistique (variables: date de naissance, genre, nationalité)
Il s'agit d'une synthèse des résulats et observations  tirée des carnets suivants:
* [Carnet - Distribution naissances](Colab_notebooks_examen/Distribution_naissances_fashiondesigners.ipynb)
* [Carnet - Distribution des nationalités](Colab_notebooks_examen/Distribution_nationalités_fashiondesigners.ipynb)
* [Carnet - Affinage de la distribution des nationalités](Colab_notebooks_examen/Affinage_Distribution_nationalités_fashiondesigners.ipynb)
* [Carnet - Analyse des nationalités](Colab_notebooks_examen/Analyse_nationalités.ipynb)
* [Carnet - Analyse des genres](Colab_notebooks_examen/Analyse_genres.ipynb)

## Distribution des naissances et des genres dans le temps 

![image](https://github.com/czeacach/fashion_designers/assets/147306689/76307f8c-2af7-40b8-93d5-d20d083729c4)
**Commentaire du diagramme en bâtons représentant la distribution des années de naissance de l'effectif total**

**Effectif total = 3807 individus (= lignes) du dataframe**

On remarque que les effectifs croissent globalement jusqu'à 1985, puis on observe un déclin très important, avec une remontée en 2000.
Il y'a donc eu moins de créateurs/trices de mode né.e.s entre 1985 et 2000. Peut-on l'expliquer par la conjoncture économique du début des années 2000 (crise des subprimes) qui expliquerait une baisse dans les effectifs de cette profession certainement plus précaire et donc moins plebiscitée en temps de crise?

![image](https://github.com/czeacach/fashion_designers/assets/147306689/27bf3069-bc01-4a87-b6a2-b99aabc65772)
**Commentaire du diagramme en barres représentant la distribution des années de naissance de l'effectif par période de 10 ans avec indication de la proportion des hommes et des femmes pour chaque période.**

En ce qui concerne la distribution de la fréquence des genres, on constate que les femmes ont toujours représenté plus de la moitié ou la moitié des effectifs. Au 19e siècle, elles étaient majoritairement représentées, plus de 60%, puis au cours du 20e siècle, la fréquence relative varie entre 46% et 62%. Comme en Occident (du moins) le domaine de la création/fabrication était un des seuls domaines où les femmes avaient la possibilité d'être professionnellement actives, ces résultats sont peu surprenants. 

## Distribution des nationalités (=country of citizenship) et des régions du monde des nationalités

**Effectif total = 3807 individus (= lignes) du dataframe**

 **Nombre de nationalités différentes: 164**

### Répartition de la variable "nationalité" dans la population

***

<img width="257" alt="image" src="https://github.com/czeacach/fashion_designers/assets/147306689/0f5dbe99-bacf-494f-8aa0-7ec72effd0b8">


***


**On observe une très grande dispersion de la variable nationalité**

* 25% (premier quartile) : Le premier quartile est à 1. Cela signifie que 25% des nationalités sont présentes 1 fois.

* 50% (deuxième quartile, médiane) : La médiane de la colonne 'freq' est de 3. Cela signifie que 50% des nationalités sont présentes 3 fois ou moins.

* 75% (troisième quartile) : Le troisième quartile est à 13.25. Cela indique que 75% des nationalités sont présente moins que 13.25 fois.

### Nationalités les plus représentées dans la population

![image](https://github.com/czeacach/fashion_designers/assets/147306689/c63f1efd-9461-413f-8c5f-e3b7015dc2ef)

**Commentaire**

* On observe que la nationalité de loin la plus représentée au sein de la population des créateurs.trices de mode est la nationalité étasunienne.

* Les autres nationalités les plus représentées proviennent toutes de pays européens excepté le Japon.

* On constate que ces pays sont également pour la plupart des pays reconnus dans l'industrie de la mode, puisqu'on y trouve des capitales de la mode ( Paris, Londres, Milan et New York), ainsi que Tokyo, une des nouvelles capitales de la mode.

On vera grâce à l'analyse géographique, que les lieux de formation des créateurs/trices de mode se trouvent également le plus souvent dans ces pays. 

_**NB**: il est important de noter que cette surepresentation de l'Europe et des Etats-Unis résulte en partie de la qualité des données. Un biais eurocentré dans leur production est probable._


### Pourcentage des continents des nationalités des créateurs.trices de mode par période de 25 ans (= génération)

![image](https://github.com/czeacach/fashion_designers/assets/147306689/8e879cf9-d8e9-4573-a4eb-048a9c9dc5bd)

**Commentaire**

On voit que la distribution des naissances par période de 10 ans par fréquence de continent de nationalité est homogène dans le temps, mais que, tout comme pour les nationalités, les modalités de variables sont réparties inégalement avec une présence plus massive de l'Europe, de l'Amérique du Nord et de l'Asie.

* On remarque que l'Europe reste le principal continent de nationalité des créateurs et créatrices de mode au cours du 19e et du 20e siècle.

* L'Amérique du Nord reste également omniprésente depuis le 19e siècle.

* L'Asie émerge à partir des années 1930.


**NB:** **Après une première analyse sur 7 continents (Amérique du Nord, Amériquedu Sud, Afrique, Océanie, Afrique, Asie, Europe), il a été nécessaire de réaliser une analyse plus fine en découpant l'Europe en plusieurs régions**, car ce continent était très majoritairement représenté dans l'ensemble des générations. J'ai choisi d'employer les divisions des régions d'Europe proposées par le schéma géographique des Nations Unies, créé pour l'analyse statistique. Ces régions sont les suivantes: Europe du Nord, Europe de l'Ouest, Europe de l'Est, Europe du Sud(voir image ci-dessous)

![image](https://github.com/czeacach/fashion_designers/assets/147306689/472e857b-9369-4b8a-84ef-e60a15528383)


**NB:** **Le choix des catégories crée des biais d'analyse** --> par ex. le Moyen-Orient est classé dans l'Asie, il serait judicieux d'affiner en utilisant des catégories plus fines au niveaux d'autres régions du monde également.


![image](https://github.com/czeacach/fashion_designers/assets/147306689/d81eec94-93c7-412a-8282-76d65ef2c3f1)

**Commentaire**

On constate que l'Europe de l'Est est la moins représentée, sauf pour la période 1826-1850 (empire austro-hongrois, mouvements artisitiques à Vienne?).
A partir du 20e siècle, on constate une répartition homogène entre l'Europe du Sud, de l'Ouest et du Nord avec un léger déclin de l'Europe du Sud à partir de 1976, au profit de l'Europe de l'Est.

### Evolutions notables des effectifs des régions des nationalités des créateurs.trices de mode

*A l'aide d'un tableau de contingence, on peut visualiser la dépendance entre deux variables qualitatives observées sur une même population (ici générations et région de nationalité).*

**Effectifs totaux = 2661**

***

<img width="422" alt="image" src="https://github.com/czeacach/fashion_designers/assets/147306689/92b4f258-fdcd-47dc-9592-d2849760fdcd">

***

*Pour mesurer la dépendance entre ces deux variables on utilise se tableau pour réaliser le test statistique du Chi2 qui permet de tester l'hypothèse 0, selon laquelle les deux variables seraient indépendantes.*

***
<img width="490" alt="image" src="https://github.com/czeacach/fashion_designers/assets/147306689/f88487f1-2fef-42cc-a462-8b91748aa872">

***

*La p-value va nous permettre de rejeter ou accepter l’hypothèse d’indépendance. En dessous de 5% (0.05), on considère que le p est suffisamment faible pour rejeter l’hypothèse d’indépendance ce qui revient à dire que les écarts observés dans le tableau ne sont pas dû au biais d’échantillonnage, et qu’il y a donc un lien entre nos deux variables.*

**la p-value est très faible, on peut donc rejeter l'hypothèse d'indépendance, les deux variables sont corrélées.**

*Le test de Cramer sert à calculer l’intensité du lien entre les deux variables étudiées*

Si la valeur est égale ou inférieure à 0.2, Le résultat est faible. Bien que le résultat soit statistiquement significatif, les variables ont un lien d'association faible. **La valeur du test de Cramer étant ici de 0.14, il nous indique que les variables ont un lien d'association faible**


![image](https://github.com/czeacach/fashion_designers/assets/147306689/d872c704-a99c-4019-b2a0-54fb4ac1cb5b)


**Commentaire de la carte thermique qui contient les résidus pondérés ( = écarts entre les fréquences attendues et observées)**

* On observe peu de changements drastiques entre les nationalités des créateurs.trices de mode entre les différentes générations. Les seules régions où l'on remarque des changements notables sont l'Afrique, le Sud de l'Europe et, dans une moindre mesure, l'Asie.

* Les effectifs de créateurs.trices de mode augmentent drastiquement en ce qui concerne l'Afrique pour la période 1976-2000. Toutefois, attention à la faiblesse des effectifs pour la période 1901-1925 qui peut avoir contribué à augmenté cette tendance.

* Les effectifs de l'Europe du Sud augmentent dans la première moitié du 20e siècle puis déclinent, surtout à partir de 1976.

* Pour l'Asie, on constate qu'il y a moins de créateurs.trices de mode au début du 20e siècle et que les effectifs augementent à partir des années 1950.


![image](https://github.com/czeacach/fashion_designers/assets/147306689/0d465d32-8382-4836-9ae8-6631a5aa581d)

**Commentaire de la carte factorielle**

* On constate que l'Amérique du Nord, du Sud, le Nord de l'Europe et l'Europe de l'Ouest ne varient presque pas au fil des générations. En effet il sont placé presque à 0 sur l'axe des x qui vaut 80% de la variance.

* On voit que l'Afrique est allignée avec la génération 1976-2000 puisqu'on l'a vu avec les résidus pondérés c'est dans cet génération que les effectifs augmentent considérablement. Idem pour l'Europe du Sud et la période 1901 et 1925.

### Evolution notables des génération au niveau de la variable combinée:genre/région d'origine

Après avoir réalisé un tableau de contingence et le test du Chi2, on a réalisé cette carte thermique qui représente les résidus pondérés

![image](https://github.com/czeacach/fashion_designers/assets/147306689/2b4bff8d-8f88-4078-a304-228ea480fdf6)

**Commentaire**

* Pour la première moitié du 20e siècle, les variations les plus importantes concernent les hommes asiatiques pour le début du 19e siècle,qui sont moins représentés qu'attendu, les hommes d'Europe du Sud entre 1926 et 1950, plus représentés qu'attendu.

* Pour la période 1976-2000, on observe des variations importantes de effectifs chez les femmes. Les femmes d'Europe de l'Est sont plus représentées qu'attendu et les femmes d'Europe de l'Ouest moins représentées qu'attendu.Il faudrait confirmer cette tendance avec la génération suivante.








