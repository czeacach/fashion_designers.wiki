# Spatialisation des lieux d'études  

Il s'agit d'une synthèse des résulats et observations tirée du carnet suivant: [Carnet - Analyse géographique](Colab_notebooks_examen/wdt_spatialisation_lieux_d'études.ipynb)

Ce carnet explore les données relatives aux lieux de formation des créateurs et créatrices de mode pour répondre aux questions suivantes:

* Quels sont les pays/régions du monde où se forment/se sont le plus formé.e.s les créateurs.trices de mode?

* Des pôles de formation se sont-ils dessinés à certaines périodes ? Si oui, où et quand ? Comment ont-ils évolué dans le temps?

## Informations sur le dataframe servant de support à la création des cartes

Effectif total de la population = 1074 individus (= lignes) du dataframe


## Cartographie de l'ensemble des lieux d'études des créateurs.trice de mode (vision synchronique)

![image](https://github.com/czeacach/fashion_designers/assets/147306689/15d10a2f-fbed-47c0-bb1a-ae690dc933b5)

**Commentaire**

On voit que les lieux d'études principaux des créateurs.trices de mode se trouvent majoritairement en Europe et aux Etats-Unis.
La répartition en Europe est plus homogène que dans les autres continents, dans lesquels un ou deux pays dominent:

* En Amérique, il s'agit des Etats-Unis.

* En Asie, du Japon et également de l'Inde.

* En Afrique, il s'agit du Nigeria et du Ghana.

_Il est intéressant de remarquer que, indépendamment des pays et des continents, ces lieux d'études se concentrent plutôt aux frontières des Etats qu'à l'intérieur de ces derniers et se concentrent notamment sur les côtes. On peut se demander si cela est dû aux liens entre industrie textile et commerce maritime et donc à l'importance historique des villes portuaires?_

### Focus sur les deux régions les plus représentées: l'Europe et les Etats-Unis

![image](https://github.com/czeacach/fashion_designers/assets/147306689/d8a6f856-33a9-4613-86bc-ee3b3f110e5c)

**Commentaire Europe**
* On observe les lieux d'études par lesquels sont passé.e.s les créateurs et créatrices de mode sont particulièrement concentrés au Nord de l'Europe( Royaume-Uni et Pays-Bas et Belgique). Dans ces pays, les centres sont les villes d'Anvers pour la Belgique, de Rotterdam et d'Amsterdam pour les Pays-Bas et de Londres pour le Royaume-Uni.

* Les lieux d'études des créateurs.trices de mode au Royaume-Uni sont dispersés sur l'ensemble du territoire, contrairement aux autres pays d'Europe.

* En ce qui concerne la France, les lieux d'études sont presques tous concentrés à Paris.

* En ce qui concerne l'Italie, les lieux d'études sont plutôt concentrés dans le nord du pays (Rome, Milan, Bologne, Florence)

Ainsi, outre les villes où l'on trouve de grands ports, les centres culturels importants sont également très représentés.

![image](https://github.com/czeacach/fashion_designers/assets/147306689/abb353f4-deab-4862-8513-7dc73af25049)

**Commentaire Etats-Unis**

* Les lieux de formations des créateurs et créatrices de mode sont répartis de manière peu homogène sur l'ensemble du territoire.

* Ils se concentrent plutôt à l'Est, et principalement sur les deux côtes, surtout au Nord de la côte Est où New York et particulièrement dominant. Sur la côte Ouest, les pôles de formation  sont Los Angeles et San Francisco.

## Affichage dynamique en relation avec les générations (périodes de 25 ans)

### Répartition des effectifs des lieux d'études par génération

**Grande dispersion de la variable "educated at"**
![image](https://github.com/czeacach/fashion_designers/assets/147306689/62fb8949-3612-46dd-8d38-64e3174f9f88)

**Commentaires**
* Les effectifs des lieux d'études des créateurs et créatrices de mode sont peu homogène pour la période étudiée (population née entre 1826-2000).

* On constate une augmentation nette après la Seconde Guerre mondiale. Cela pourait s'expliquer par le changement des modes de consommations pendant les Trentes glorieuses et donc une demande supérieure en vêtements et donc la création de formations spécifiques? Toutefois, il faudrait faire un travail de classement des établissements de formation par classe pour s'en assurer, car plusieurs d'entre eux relèvent du domaine des arts et pas nécessairement de l'industrie. Cela pourrait aussi s'expliquer par une certaine démocratisation des études après la Seconde Guerre mondiale.

_**NB:** Pour le 19e siècle, il ne faut pas oublier que les données de notre population est certainement incomplète et que les lieux de formation des créateurs.trices de mode ne sont pas nécessairement renseignés, d'autant plus qu'ils/elles effectuaient probablement d'autres formes de formation, plutôt sous la forme d'un apprentissage chez un tailleur ou une couturière._


### Commentaire carte à point (évolution des lieux d'études) (vision diachronique)

[Lien vers la visualisation de la carte à point en format html](https://drive.google.com/file/d/1V_kGXhY3IgGvbfXEPbGJpI5C-92adhD4/view)

**(Génération née entre 1876-1900 --> Etudes env. 1886 et 1920)**

<img width="575" alt="image" src="https://github.com/czeacach/fashion_designers/assets/147306689/71fbfb60-c414-4d78-962f-dc24ed54224c">

* On remarque qu'à la fin du 19e siècle les pôles de formation se trouvaient en Europe centrale, à Paris et à Vienne, deux centres importants pour les avant-gardes artistiques à cette époque, on peut donc se demander s'il y a un lien avec la formations des créateurs et créatrices de mode.

**(Génération née entre 1901-1925--> Etudes env. 1921 et 1945)**

<img width="575" alt="image" src="https://github.com/czeacach/fashion_designers/assets/147306689/36ec8704-531b-4ab8-a49f-6818ba7e0121">

* On remarque que les Etats-Unis et New-York plus spécifiquement deviennent un pôle majeur de formation par lequel passent les créateurs et créatrices de mode. On dénombre quelques lieux de formation en Asie, et plus spécifiquement au Japon.

**(Génération née entre 1926-1950 --> Etudes env. 1946-1970)**

<img width="576" alt="image" src="https://github.com/czeacach/fashion_designers/assets/147306689/a5c624cb-58cb-41c0-b462-683b6ba71bf7">

* Durant cette période, on observe que l'Europe du Sud et l'Europe centrale deviennent des régions de formation pour les créateurs et créatrices de mode. Le Moyen-Orient émerge également comme nouveau lieu de formation et en Asie, l'Inde, ce qui peut s'expliquer par l'Indépendance de l'Inde et la création de l'Etat d'Israël. 

* Le Japon s'affirme comme pôle de formation après la Seconde Guerre mondiale.

**(Génération née entre 1951-1975 --> Etudes env. 1971-1995)**

<img width="578" alt="image" src="https://github.com/czeacach/fashion_designers/assets/147306689/521db615-95f4-40c0-8096-979c67a342f7">

* Pour la génération des créateurs et créatrices de mode né.e.s après la Seconde Guerre mondiale, l'Europe du Nord (Royaume-Uni, Belgique, Pays-Bas) s'affirme comme pôle majeur de la formation.

* Quelques lieux de formation commencent à apparaitre en Afrique, en Amérique latine et en Océanie.

**(Génération née entre 1976-2000 --> Etudes env. 1996-2020)**

<img width="576" alt="image" src="https://github.com/czeacach/fashion_designers/assets/147306689/a4980ed8-96c4-48e5-8616-ad3c71efd675">

* Pour cette génération un nouveau pôle de formation émerge: la côte Ouest de l'Afrique (Nigeria et Ghana). La côte Ouest des Etats-Unis s'affirme comme un pôle de formation important. Les principaux pôles de formation restent l'Europe du Nord et la côte Est des Etats-Unis


