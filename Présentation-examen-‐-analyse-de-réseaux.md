# Analyse de réseaux (relation personne-personne / relation personne-organisation)

Il s'agit d'une synthèse des résulats et observations tirée du carnet suivant:
[Carnet - Analyse de réseaux](wdt_réseaux_relations_professionnelles_fashiondesigners.ipynb)

Ce carnet analyse les relations réciproques entre créateurs.trices de mode entre eux.elles et avec des organisations où ils ont travaillé, étudié ou auxquelles ils ont adhérés en temps que membre. Il s'efforce de répondre aux questions suivantes:

* Peut-on observer une intensification/diminution des relations réciproques entre les créateurs/créatrices de mode?

* Peut-on observer une intensification/diminution des relations entre les créateurs/créatrices de mode et certaines institutions/groupes?

* Peut-on observer des institutions/personnes particulièrement connectées dans le domaine de la création de la mode?

**NB:** *A cause de l'absence de données complètes portant sur la durée des relations entre personnes et entre personnes et institutions ( relations professionnelles, d'études ou membre d'un groupe), celles-ci ont été virtuellement reconstruites à l'aide d'une estimation de la durée des études et d'un emploi. On considère que les années d'études se déroulent entre 17 et 27 ans de la vie d'une personne de notre population et que la relation professionnelle dure de 28 à 64 ans de la vie d'une personne de notre population. Ce choix méthodologique induit donc un biais dans les résulats, qu'il faut interpréter avec nuance.*

## Informations sur le dataframe servant de support à la création des graphes

**Effectif total de la population = 2667 individus (= lignes) du dataframe**

**Grande dispersion des années de naissances**

![image](https://github.com/czeacach/fashion_designers/assets/147306689/faf4ca09-3237-45ec-a639-e08001a8b15e)

Ce diagramme en violon montre que les années de naissance sont très dispersées et que le gros des effectifs se situe dans la deuxième moitié du 20e siècle. 

**Choix des périodes**

Ainsi, comme les effectifs sont très réduits pour le 19e siècle, j'ai décidé de faire courir la première période jusqu'en 1921, pour ensuite partager le reste de la population par des périodes de 50 ans.

Les effectifs totaux sont répartis de la manière suivante par période:

* 1801_1921:     272
* 1921_1971:    1266
* 1971_2021:    1129

On étudie les réseaux liés à différents types de relations (educated at / member of / employer), toutefois les données concernant ces deux dernières propriétés étant incomplètes pour la majorité des effectifs, l'analyse se concentre surtout sur l'analyse des relations liées aux formations. 

**Répartition des effectifs en fonction des propriétés **

* educated_at:   2101
* employer:   377
* member_of:    189


## Evolution dans le temps des réseaux personne-organisation

### Réseaux personne organisation - période 1801-1921
![image](https://github.com/czeacach/fashion_designers/assets/147306689/7c86a920-5a32-41fd-9d3d-89f846693bb3)

### Réseaux personne organisation - période 1921-1971
![image](https://github.com/czeacach/fashion_designers/assets/147306689/4339c0b4-e875-4eff-82b7-584410d12311)

### Réseaux personne organisation - période 1971-2021
![image](https://github.com/czeacach/fashion_designers/assets/147306689/54b79521-f434-4db6-9b21-64de0cb72f5d)

**Commentaire**

* On remarque que les réseaux s'intensifient avec l'augmentation des effectifs, mais que la densité du graphe (= rapport entre le nombre de liens observés et le nombre de liens d'un graphe complet), reste faible: 0,0133 pour la période 1801-1921 /  0.0029 pour la période 1921-1971 / 0.0036 pour la période 1971-2021.

* En effet, on observe des cliques coexistant avec des îlots peu ou pas connectés à celles-ci. Certain.e.s créateurs.trices de mode sont très connecté.e.s via certaines organisations, notamment les écoles les plus reconnues pour la période  1971-2021 (Central Saint Martins / Parsons School of design) alors que d'autres sont isolé.e.s de ces groupes.

## Analyse des réseaux personne-personne

### Période 1801-1921

![image](https://github.com/czeacach/fashion_designers/assets/147306689/8714a1b4-2db0-44da-adb4-ad75ae35eae4)

**Commentaire**
Cette composante du graphe des relations personne-personne pour la période 1801-1921 permet de visualiser les réseaux viennois liés à la création de mode. On constate l'omniprésence de l'Université d'Arts appliqués de Vienne et du mouvement de la Sécession viennoise, qui a réalisé des créations textiles.

### Période 1971-2021

[Lien vers la visualisation du graphe en format html](https://drive.google.com/file/d/1G8FzN5rKZBVFcxXGv2dm4jVR51lreDUY/view)

<img width="411" alt="image" src="https://github.com/czeacach/fashion_designers/assets/147306689/7b16e728-01e2-49f7-b76d-7325e4fb882e">

<img width="391" alt="image" src="https://github.com/czeacach/fashion_designers/assets/147306689/e8fea3b8-b504-44ac-93d1-0cc36f79346d">

<img width="244" alt="image" src="https://github.com/czeacach/fashion_designers/assets/147306689/7480e160-ae91-4ed3-a4a9-754440ff0688">


**Commentaire**

* On voit qu'il existe certains réseaux importants(cliques) entourés d'une constellation de micro-réseaux.

* On observe ici l'émergence de nouveaux acteurs dans le monde de la création de mode comme des actrices ou des stars de la téléréalité qui sont isolées des réseaux principaux (outsiders du champ) puisqu'elles n'ont pas de formation dans la mode et qu'il s'agit d'une activité professionnelle annexe. La formation dans le domaine de la mode semble être un élément structurant pour cette période. _Bien sûr, comme cette analyse de réseaux se concentre majoritairement sur les liens liés à la formation (propriété "educated at"), cela induit un biais majeur d'analyse. Comme ces personnes sont des célébrités, il est vraissemblable qu'elles sont connectés aux personnes formant ces cliques via d'autres types de réseaux._

* Les intermédiaires (*brokers*), Mich Dulce et Hushidar Mortezaie, sont  des créateurs.trices de mode inconnus du grand public, mais reconnus au sein du champ qui ont tous les deux suivi une formation dans la mode et sont passé.e.s par les écoles les plus reconnues: Parsons School of Design et Central Saint Martin's.







