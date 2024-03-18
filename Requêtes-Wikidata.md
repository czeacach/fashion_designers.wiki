## Requête pour trouver les occupations de l'effectif

Il faudrait ensuite exporter les résultats en CSV et les importer dans une base de données créée à cet effet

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
ORDER BY DESC(?eff)

```

## Requête pour trouver les personnes liées à l'occupation fashion designer ou au domaine de travail fashion design:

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