# Le champ de la mode vestimentaire dans le monde, du 19e au 21e siècle

## Problématique et questions de recherche

Ce projet vise à étudier les relations entre les changements intervenus dans le domaine de la mode vestimentaire depuis le 19e siècle jusqu’à nos jours et la position des créateurs/créatrices de mode, en analysant la structure et les dynamiques de ce dernier.
**_Autrement dit, il s'agir d'étudier l'évolution du champ de la mode, sous l'angle de la création, en s'intéressant spécifiquement aux créateurs et créatrices de mode ainsi qu'aux créations qu'ils/elles ont produites._**
Il s'agira de voir dans quelle mesure l'évolution des créations de mode est corrélée à l'évolution des propriétés des créateurs/trices de mode dans le champ.

**On se posera les questions de recherche suivantes**:

**Comment les propriétés des créateurs/créatrices de mode évoluent-elles au fil du temps?(générations, genre, nationalité, relations, type de formation, lieux de formation). Certaines de ces propriétés sont-elles structurantes pour cette population?** 
* _Y a-t-il plus de créateurs.trices de mode à certaines périodes?_
* _Y a-t-il plus de femmes/d'hommes créateurs.trices de mode à certaines périodes?_
* _Y a-t-il eu une évolution notable de l'origine géographique des créateurs/créatrices de mode?_
* _Peut-on observer une intensification/diminution des relations réciproques entre les créateurs/créatrices de mode?_
* _Peut-on observer une intensification/diminution des relations entre les créateurs/créatrices de mode et certaines institutions/groupes?_
* _Des pôles de formation se sont-ils dessinés à certaines périodes? Si oui, où et quand ? Comment ont-ils évolué dans le temps?_

**Les questions pas explorées dans l'analyse de données**

_(Par faute de temps)_

* _Quelle(s) formation(s) ont suivi les créateurs/créatrices de mode? Dans quel domaine?_
* _Les types de formation suivies par les créateurs/créatrices de mode ont-elles évolué dans le temps?_
* _Quelles autres activités professionnelles ont-ils/elles poursuivi en dehors de la création de mode vestimentaire?_


_(Par faute de données incomplètes ou inexistantes)_

* _Quels changements (de style, de techniques, de type) peut-on observer dans la création de mode vestimentaire? ( Par exemple, y a-t-il eu une augmentation des créations de mode masculine au cours du temps? )_
* _Ces changements sont-ils corrélés avec l'évolutions des propriétés des créateurs/créatrices de mode?_
* _Des pôles de création se sont-ils dessinés à certaines périodes ? Si oui, où et quand ? Comment ont-ils évolués dans le temps?_

**Lien avec l'actualité**

La question du manque de diversité des profils des créateurs/trices de mode des maisons les plus prestigieuses a d'ailleurs récemment été soulevée par les médias, comme dans [cet article du _New-York Times_](https://www.nytimes.com/2023/10/11/style/designers-kering-diversity.html), dont l'image de couverture est représentée ci-dessous:

Le titre de l'article **"Why is the industry going backward when it comes to diversity and designers?"** indiquerait qu'il y a eu par le passé plus de diversité dans leurs profils. Ce projet permet, entre autres, d'apporter des éléments soutenant ou réfutant ce postulat.

![Article du New York Times](https://static01.nyt.com/images/2023/10/10/fashion/KERING-WOMEN/KERING-WOMEN-jumbo.jpg?quality=75&auto=webp)


## Projet: modèle conceptuel, production  et analyse de données

### [](https://github.com/czeacach/fashion_designers/wiki/Probl%C3%A9matique-et-questionnement)Phase exploratoire

-   [Problématique et questionnement](https://github.com/czeacach/fashion_designers/wiki/Probl%C3%A9matique-et-questionnement)
-   [Listes de créateurs/créatrices de mode](https://github.com/czeacach/fashion_designers/wiki/Liste-de-cr%C3%A9ateurs.trices-de-mode)
-   [Catalogue des informations](https://github.com/czeacach/fashion_designers/wiki/Catalogue-des-informations)

### [](https://github.com/Sciences-historiques-numeriques/astronomers/wiki#cr%C3%A9ation-de-la-base-de-donn%C3%A9es)Création de la base de données et requêtes SQL

-   [Commentaire du modèle conceptuel](https://github.com/czeacach/fashion_designers/wiki/Mod%C3%A8le-conceptuel-(MCD):-commentaire)
-   [Modèle logique ou relationnel](https://github.com/czeacach/fashion_designers/wiki/Mod%C3%A8le-logique-ou-relationnel)
- [Requêtes SQL](https://github.com/czeacach/fashion_designers/wiki/SQL-requ%C3%AAtes)

### [](https://github.com/Sciences-historiques-numeriques/astronomers/wiki#r%C3%A9cup%C3%A9ration-et-analyse-de-donn%C3%A9es-existantes)Récupération et analyse de données existantes

-   [Explorer DBpedia](https://github.com/czeacach/fashion_designers/wiki/Explorer-Dbpedia)
-   [Explorer Wikidata](https://github.com/czeacach/fashion_designers/wiki/Explorer-Wikidata)
-   [Requêtes Wikidata](https://github.com/czeacach/fashion_designers/wiki/Requ%C3%AAtes-Wikidata)

### [](https://github.com/czeacach/fashion_designers/wiki#Analyse-de-donn%C3%A9es-de-Wikidata)Analyse des données de Wikidata (notebooks Python)

 -   [Distribution des naissances dans le temps](https://github.com/czeacach/fashion_designers/blob/main/Colab_notebooks_examen/Distribution_naissances_fashiondesigners.ipynb)
-   [Nationalités: analyse des données](https://github.com/czeacach/fashion_designers/blob/main/Colab_notebooks_examen/Analyse_nationalit%C3%A9s.ipynb)
-   [Genres: analyse des données](https://github.com/czeacach/fashion_designers/blob/main/Colab_notebooks_examen/Analyse_genres.ipynb)
-   [Distribution des nationalités dans le temps](https://github.com/czeacach/fashion_designers/blob/main/Colab_notebooks_examen/Distribution_nationalit%C3%A9s_fashiondesigners.ipynb)
-   [Affinage de la distribution des nationalités dans le temps](https://github.com/czeacach/fashion_designers/blob/main/Colab_notebooks_examen/Affinage_Distribution_nationalit%C3%A9s_fashiondesigners.ipynb)
-   [Analyse de réseaux](https://github.com/czeacach/fashion_designers/blob/main/wdt_r%C3%A9seaux_relations_professionnelles_fashiondesigners.ipynb)
-   [Analyse spatiale des lieux d'études](https://github.com/czeacach/fashion_designers/blob/main/Colab_notebooks_examen/wdt_spatialisation_lieux_d'%C3%A9tudes.ipynb)

### [](https://github.com/czeacach/fashion_designers/wiki/Images-%E2%80%90-Analyse-de-donn%C3%A9es)Images-Analyse de données de Wikidata
-   [Images- Analyse de données](https://github.com/czeacach/fashion_designers/wiki/Images-%E2%80%90-Analyse-de-donn%C3%A9es)

### Pages du wiki avec synthèse des résultats des diverses analyses

- [Analyse statistique](https://github.com/czeacach/fashion_designers/wiki/Pr%C3%A9sentation-examen-%E2%80%90-Analyse-statistique)
-  [Analyse de réseaux](https://github.com/czeacach/fashion_designers/wiki/Pr%C3%A9sentation-examen-%E2%80%90-Analyse-de-r%C3%A9seaux)
- [Analyse géographique](https://github.com/czeacach/fashion_designers/wiki/Pr%C3%A9sentation-examen-%E2%80%90-Analyse-g%C3%A9ographique)


## Conclusions ( Résultats)

* **La proportion de femme et d'hommes dans la population est homogène et reste stable dans le temps. Toutefois, on remarque des que les effectifs d'hommes et de femmes varient plus dans certaines régions à certaines époques**. On remarque ainsi que pour la génération née entre 1976 et 2000, la proportion d'hommes augmente pour l'Asie et décline pour l'Europe du Sud, tandis que la proportion de femme décline en Europe de l'Ouest et augmente en Amérique du Nord et surtout en Europe de l'Est.

* **Les nationalités (pays de citoyenneté) et les régions de formation de la population évoluent au fil du temps, mais les changements n'affectent pas toutes les régions: l'Europe et l'Amérique du Nord sont toujours les régions les plus représentées, suivie par l'Asie de manière durable dès les années 1930**. 

* **Il existe des nationalités dominantes par région**, pour l'Europe: la France, le Royaume-Uni et l'Italie, pour l'Amérique du Nord les Etats-Unis et pour l'Asie le japon. Il s'agit de pays reconnus comme centres dans l'Industrie de la mode. 

* **l'Analyse spatiale nous montre que les centres de formation on eux aussi évolué dans le temps, avec une représentation durable plus importante des Etats-Unis et de l'Europe**: l'Est et Ouest de l'Europe ainsi que l'Amérique du Nord dominants au 19e siècle vont coexister avec des pôles de formation qui apparaissent en Europe du Nord dès le début du 20e siècle et pour la génération née entre 1951-1976 au Nord de l'Europe de l'Ouest mais aussi en Asie: au Japon  et en Inde. Des pôles de formations apparaissent au Moyen-Orient, sur la côte Ouest des Etas-Unis et au Nigeria pour la génération des créateurs-trices de mode nés entre 1976 et 2000. 

* **Ces lieux de formations ne sont pas répartis de manière homogène sur les territoires des continents**, ils se concentrent, à part pour l'Europe, dans certains pays, et plus spécifiquement dans certaines villes, soit des capitales ou des grandes villes ou souvent sur les côtes. **Il s'agit souvent de "capitales de la mode".**


* **Les réseaux réciproques entre créateurs.trices de mode/mais aussi entre créateur.trices et institutions augmentent à partir de 1921, mais ne sont pas très denses**. En effet, **des îlots denses (cliques) coexistent avec une multitudes de petites réseaux indépendants peu ou pas reliés**, auxquels  qu'on peut interpréter de diverses manières. **On y trouve  des réseaux nationaux/régionaux plus réduits, des réseaux de création moins commerciaux/avant-garde et également des "outsiders" du monde de la mode**, dont la création de mode ne relève pas de leur activité principale (musiciens, célébrités). 

* **On remarque que d'autres domaines sont reliés à la création de mode: l'art, la musique et le show-businesse**. Pour la période 1801-1921, on remarque que la création de mode était en lien avec le mouvement artistique de la Sécession viennoise, qui s'est intéressé au textile dans ses créations, surtout à partir de 1976 on remarque que des "célébrités" sont actives dans le domaine de la mode, mais que c'est une activité accessoire.

* Dans l'analyse des réseaux des institutions de formations par lesquelles sont passé.e.s les créateurs.trices de mode, **on remarque que les institutions anglo-saxonne et principalement étas-uniennes sont les plus connectées aux autres institutions et que les lieux de formations les plus connectés sont localisés dans les capitales de la mode(New York, Londres, Paris,...)**. On constate également le rôle d'"institutions préparatoires" particulièrement connectées, parce que beaucoup de créateurs.trices de mode y effectuent la première partie de leur formation( équivalent du BA).

* **On voit apparaître des individus qui jouent le rôle d'intermédiaires** entre les deux cliques principales ou une clique et un réseau secondaire. Il s'agit de **créateurs.trices de mode inconnus du grand public, mais reconnus à l'intérieur du champ**.

## Conclusions (Méthodologie)

* **Importance du choix des catégories (modélisation) au moment de la production des données (régions du monde, périodes temporelles) --> importance de questionner les catégories.**

* Importance de la qualité des données pour répondre aux questions.

* **Liens entre les résultats des différents carnets / carnet pouvant faciliter la catégorisation dans un autre carnet ( carte à points des naissances pour réaliser les catégories des régions de nationalité)**

* **Déstablisation due au changement d'échelle: réflexe de vouloir revenir à l'individu, permet d'adopter un regard différent sur la discipline historique.**

* **Intérêt heuristique: voir des éléments invisibles à l'oeil nu,  le quantitatif et le qualitatif ne s'excluent pas, le quantitatif peut être au service du qualitatif.**

* Intérêt méthodologique: présenter des résultats sous la forme de modèles statistiques.


 


  

