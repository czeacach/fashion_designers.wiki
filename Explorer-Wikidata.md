## Outils pour les requêtes

-   [SPARQL Endpoint](https://query.wikidata.org](https://query.wikidata.org/))
-   [Query builder](https://query.wikidata.org/querybuilder/?uselang=en](https://query.wikidata.org/querybuilder/?uselang=en))
-   [SPARQL query service/queries](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/queries)
-   [Structure of statements in Wikidata](https://www.wikidata.org/wiki/Help:Statements)]
-   [Wikidata Property Explorer](https://prop-explorer.toolforge.org/)

## Inspection des notices

[Alexander McQueen](https://www.wikidata.org/wiki/Q207939)

[Donna Karan](https://www.wikidata.org/wiki/Q464497)

[Paul Poiret](https://www.wikidata.org/wiki/Q631884)

[Mary Quant](https://www.wikidata.org/wiki/Q234147)

[John Galliano](https://www.wikidata.org/wiki/Q313607)

[Madeleine Vionnet](https://www.wikidata.org/wiki/Q266934)


**Propriétés qui permettent de retrouver toute la population:**

-   [occupation](https://m.wikidata.org/wiki/Property:P106)
-   [field of work](https://m.wikidata.org/wiki/Property:P101)

## Effectifs concernant 'occupation' et/ou 'field of work'

```
  SELECT (COUNT(*) as ?eff)
    WHERE {
        ?item wdt:P31 wd:Q5;  # Any instance of a human.
       wdt:P106 wd:Q2034021 # with occupation dressmaker     
    }
# wdt:P106 wd:Q3501317  # with occupation fashion designer 4607  
# wdt:P101 wd:Q29583 # field of work is fashion design 207
# wdt:P106 wd:Q4845479 # with occupation grand couturier 84
# wdt:P106 wd:Q29583  # with occupation fashion design 2
# wdt:P101 wd:Q216053 # with field of work haute couture 6
# wdt:P106 wd:Q2034021 # with occupation dressmaker 351
# wdt:P101 wd:Q28873655 # with field of work dressmaking 0

} 
```
## Effectif combinant "field of work" et "occupation"

Effectif = 5568 au 18 mars 2024
```
SELECT (COUNT(*) as ?eff)
    WHERE {
        ?item wdt:P31 wd:Q5;  # Any instance of a human.
        {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design  
        UNION
        {?item wdt:P106 wd:Q4845479} # with occupation grand couturier 
        UNION
        {?item wdt:P106 wd:Q2034021} # with occupation dressmaker 
        UNION
        {?item wdt:P106 wd:Q3610436} # with occupation personal stylist 
    }     
```
## Effectif combinant "field of work" et "occupation" plus restrictif
Effectif = 4814 au 18 mars 2024
```
SELECT (COUNT(*) as ?eff)
    WHERE {
        ?item wdt:P31 wd:Q5;  # Any instance of a human.
        {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design  
    }   
```
## Les individus

```
SELECT DISTINCT ?item ?itemLabel ?dateBirth
WHERE {
    {
       {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design  
        UNION
        {?item wdt:P106 wd:Q4845479} # with occupation grand couturier 
    }  
    ?item wdt:P31 wd:Q5;  # Any instance of a human.
          wdt:P569 ?dateBirth.
  
    SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
    } 
LIMIT 100
```
## Les individus nés au 19e et 20e siècles

```
SELECT DISTINCT ?item ?itemLabel ?year
WHERE {
    {
     {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design  
        UNION
        {?item wdt:P106 wd:Q4845479} # with occupation grand couturier 
    }  
    ?item wdt:P31 wd:Q5;  # Any instance of a human.
          wdt:P569 ?birthDate.
    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
    FILTER(xsd:integer(?year) > 1800 && xsd:integer(?year) < 2001)

    SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
    }  
ORDER BY ?year 
```
# Liste des propriétés disponibles pour ces individus

## Propriétés sortantes

**Premières propriétés:**

*  occupation | 8646
*  date of birth | 4091
*  instance of | 3967
* sex or gender | 3910
* given name | 3359
* country of citizenship | 3309
* place of birth | 2861
* family name | 2407
* educated at | 2134

```
SELECT ?p ?propLabel ?eff
WHERE {
{
SELECT ?p  (count(*) as ?eff)
WHERE {
    {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design    
    ?item wdt:P31 wd:Q5; # Any instance of a human.
            wdt:P569 ?birthDate.
    ?item  ?p ?o.

    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
    FILTER(xsd:integer(?year) > 1800 && xsd:integer(?year) < 2001)
    }
GROUP BY ?p 
    }
?prop wikibase:directClaim ?p .

SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 

}  
ORDER BY DESC(?eff)
```
## Propriétés entrantes

**Premières propriétés**

* performer | 2969 
* cast member | 2188 |  
* costume designer | 1445 |  
* producer | 755

```
SELECT ?p ?propLabel ?eff ('   ' as ?notes)
WHERE {
{
select ?p  (count(*) as ?eff)
where {
    {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design    
    ?item wdt:P31 wd:Q5; # Any instance of a human.
            wdt:P569 ?birthDate.
    ?s  ?p ?item.

        BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
        FILTER(xsd:integer(?year) > 1800 && xsd:integer(?year) < 2001)
    }
GROUP BY ?p 
    }
?prop wikibase:directClaim ?p .

SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 

}  
ORDER BY DESC(?eff)
```
## Inspection des appartenances à une organisation, avec dates si connues (membre d'une organisation)
```
SELECT DISTINCT ?item ?itemLabel ?birthYear ?statement ?organization ?organizationLabel 
                ?startYear ?endYear  ?startTime ?endTime
where {      
    {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design  
        
    ?item wdt:P31 wd:Q5; # Any instance of a human.
            wdt:P569 ?birthDate;
            # educated at
            p:P463 ?statement.
        ?statement ps:P463 ?organization.
    OPTIONAL {
                    ?statement pq:P580 ?startTime;
                    pq:P582 ?endTime.
        }
    
    BIND(REPLACE(str(?startTime), "(.*)([0-9]{4})(.*)", "$2") AS ?startYear)
    BIND(REPLACE(str(?endTime), "(.*)([0-9]{4})(.*)", "$2") AS ?endYear)
    
    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?birthYear)
    FILTER(xsd:integer(?birthYear) > 1800 && xsd:integer(?birthYear) < 2001)
        
    SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
    }
ORDER BY ?birthYear ?startYear
```
## Inspection des appartenances à une organisation, avec dates si connues (employé d'une organisation)
```
SELECT DISTINCT ?item ?itemLabel ?birthYear ?statement ?organization ?organizationLabel 
                ?startYear ?endYear  ?startTime ?endTime
where {      
    {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design  
        
    ?item wdt:P31 wd:Q5; # Any instance of a human.
            wdt:P569 ?birthDate;
            # educated at
            p:P108 ?statement.
        ?statement ps:P108 ?organization.
    OPTIONAL {
                    ?statement pq:P580 ?startTime;
                    pq:P582 ?endTime.
        }
    
    BIND(REPLACE(str(?startTime), "(.*)([0-9]{4})(.*)", "$2") AS ?startYear)
    BIND(REPLACE(str(?endTime), "(.*)([0-9]{4})(.*)", "$2") AS ?endYear)
    
    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?birthYear)
    FILTER(xsd:integer(?birthYear) > 1800 && xsd:integer(?birthYear) < 2001)
        
    SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
    }
ORDER BY ?birthYear ?startYear

```
## Liste de codes de propriétés potentiellement intéressantes:

* [P69](https://www.wikidata.org/entity/P69) = educated at
* [P1066](https://www.wikidata.org/entity/P1066) = student of
* [P4195](https://www.wikidata.org/entity/P4195) = category for employees of the organization
* [P108](https://www.wikidata.org/entity/P108) = employer (person or organization for which the subject works or worked=
* [P937](https://www.wikidata.org/entity/P937) = work location