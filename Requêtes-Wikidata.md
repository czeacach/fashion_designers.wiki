## Requête pour trouver les occupations de l'effectif

```
SELECT DISTINCT ?occupation ?eff ?occupationLabel ?occupationDescription
WHERE {
{
SELECT ?occupation (count(*) as ?eff)
 WHERE {
    {
      {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design  
     } 
     ?item wdt:P31 wd:Q5; # Any instance of a human.
          wdt:P569 ?birthDate.
     ?item  wdt:P106 ?occupation.
     BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
     FILTER(xsd:integer(?year) > 1815 && xsd:integer(?year) < 2000)
     }
    GROUP BY ?occupation
}

SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
}  
ORDER BY DESC(?eff)

```

## Requête pour trouver les personnes liées à l'occupation fashion designer ou au domaine de travail fashion design au 19e et 20e siècle:

```
SELECT DISTINCT ?item ?itemLabel ?year 
WHERE {
{
SELECT ?item ?year ?occupation
WHERE {
    {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design    
?item wdt:P31 wd:Q5; # Any instance of a human.
        wdt:P569 ?birthDate.
 ?item  wdt:P106 ?occupation.
    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
    FILTER(xsd:integer(?year) > 1800 && xsd:integer(?year) < 2001)
  }
}

SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
}  
ORDER BY DESC(?eff)

```

## Requête pour créer la table "personne"(indiquant l'identifiant, le nom, le genre et la date de naissance des créateurs/créatrices de modes):
```
SELECT DISTINCT ?item ?itemLabel ?year ?genreLabel 
WHERE {
{
SELECT ?item ?year ?genre
WHERE {
    {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design    
?item wdt:P31 wd:Q5; # Any instance of a human.
        wdt:P569 ?birthDate.
 ?item wdt:P21 ?genre.
    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
    FILTER(xsd:integer(?year) > 1800 && xsd:integer(?year) < 2001)
  }
}

SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
}  
ORDER BY ASC(?year)

```
**Les résultats ont été exportés en [CSV](https://github.com/czeacach/fashion_designers/blob/ca0990627f23d7c45bea0ae8a49fa33e81d5abe0/person.csv) et importés dans une [base de données](https://github.com/czeacach/fashion_designers/blob/6bec8aaa76e190b9edb348ce877e881544458b7d/Base%20de%20donn%C3%A9es/fashion_designers_data_analysis.db) créée à cet effet.**

## Requête pour créer la table "occupation"(indiquant l'identifiant, le nom de l'occupation, la description de l'occupation):
```
SELECT DISTINCT ?occupation ?occupationLabel ?occupationDescription
WHERE {
{
SELECT ?item ?year ?occupation
WHERE {
    {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design    
?item wdt:P31 wd:Q5; # Any instance of a human.
        wdt:P569 ?birthDate.
?item  wdt:P106 ?occupation.
 BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
 FILTER(xsd:integer(?year) > 1800 && xsd:integer(?year) < 2001)
}

}

SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
}  
ORDER BY ASC(?occupation)
```
**Les résultats ont été exportés en [CSV](https://github.com/czeacach/fashion_designers/blob/6bec8aaa76e190b9edb348ce877e881544458b7d/Fichiers_CSV/occupation.csv) et importés dans une [base de donées](https://github.com/czeacach/fashion_designers/blob/6bec8aaa76e190b9edb348ce877e881544458b7d/Base%20de%20donn%C3%A9es/fashion_designers_data_analysis.db) créée à cet effet.**

## Requête pour trouver le pays de nationalité de l'effectif et créer la table wdt_personne_nationality

```
SELECT DISTINCT ?item ?itemLabel ?year ?country ?countryLabel 
WHERE {
{
SELECT DISTINCT ?item ?country ?countryLabel 
WHERE {
    {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design    
?item wdt:P31 wd:Q5; # Any instance of a human.
        wdt:P569 ?birthDate.
 ?item wdt:P27 ?country
    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
    FILTER(xsd:integer(?year) > 1800 && xsd:integer(?year) < 2001)
SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
        } 
     ORDER BY ?year

```
## Requête pour créer la table "employer_person"(indiquant la personne, l'uri de la personne, l'employeur, l'uri de l'employeur):
```
SELECT DISTINCT ?item ?itemLabel ?employer ?employerLabel 
WHERE {
{
SELECT ?item ?year ?employer
WHERE {
    {?item wdt:P106 wd:Q3501317} # occupation is fashion designer.
        UNION
        {?item wdt:P101 wd:Q29583} # field of work is fashion design    
?item wdt:P31 wd:Q5; # Any instance of a human.
        wdt:P569 ?birthDate.
?item  wdt:P108 ?employer.
 BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
 FILTER(xsd:integer(?year) > 1800 && xsd:integer(?year) < 2001)
}

}
SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
}  
ORDER BY ASC(?year)
```