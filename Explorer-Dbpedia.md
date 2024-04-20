## Une fiche de créateur de mone dans DBPedia (données structurées)

Page dédiée au créateur de mode Tom Ford: [https://dbpedia.org/page/Tom_Ford](https://dbpedia.org/page/Tom_Ford)


**Exemples de propriétés:**

-   dbp:birthPlace
    -   URI complète de la propriété:  
    [http://dbpedia.org/property/birthPlace](http://dbpedia.org/property/birthPlace)

- dbp:birthDate
	- URI complète de la propriété:  
[http://dbpedia.org/property/birthDate](http://dbpedia.org/property/birthDate)

-   dbp:almaMater
    -   URI complète de la propriété:  
    [http://dbpedia.org/property/almaMater](http://dbpedia.org/property/almaMater)

  -   dbp:birthPlace
	  - URI complète de la propriété:  
    [http://dbpedia.org/property/birthPlace](http://dbpedia.org/property/birthPlace)

- dbp:occupation
	-  URI complète de la propriété:  
    [http://dbpedia.org/property/occupation](http://dbpedia.org/property/occupation)

## Requêtes d'exploration

### Occupation: Fashion designer

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>

SELECT DISTINCT ?thing_1 ?birthDate
WHERE { ?thing_1 dbo:occupation dbr:Fashion_designer.
    OPTIONAL { 
               ?thing_1 dbo:birthYear ?birthDate .
               }
      }

```
    
-   Cette requête liste 324 créateurs de mode (4 décembre 2023), le maximum des effectifs avec cette approche
    
    ```
    PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    PREFIX dbp: <http://dbpedia.org/property/>
    SELECT (COUNT(*) as ?effectif)
    WHERE { ?thing_1 dbo:occupation dbr:Fashion_designer .
          }
    ```

### Requête de base pour déterminer les effectifs 
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT (COUNT(*) as ?effectif)
WHERE {
  SELECT DISTINCT ?o1 ?birthDate ?birthYear
  WHERE { 
    {
          {dbr:List_of_fashion_designers ?p ?o1.}
      UNION
          {dbr:List_of_List_of_grand_couturiers ?p ?o1.}
      UNION
          {?o1 ?p dbr:Couturier.}
      UNION
          {?o1 ?p dbr:FashionDesigner.}
      UNION
          {?o1 ?p dbr:Fashion_design.}
      UNION
          {?o1 ?p dbr:Haute_couture.}

    }
    ?o1 a dbo:Person;
      dbp:birthDate | dbo:birthDate ?birthDate.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
    FILTER ( (?birthYear >= 1800
                ) ) 
          }
  }
```

Effectif = 1923

### Propriétés
### Liste des propriétés sortantes
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT ?p1 (COUNT(*) as ?eff)
WHERE { 
    {
          {dbr:List_of_fashion_designers ?p ?o1.}
      UNION
          {dbr:List_of_List_of_grand_couturiers ?p ?o1.}
      UNION
          {?o1 ?p dbr:Couturier.}
      UNION
          {?o1 ?p dbr:FashionDesigner.}
      UNION
          {?o1 ?p dbr:Fashion_design.}
      UNION
          {?o1 ?p dbr:Haute_couture.}
}
?o1 a dbo:Person;
dbp:birthDate | dbo:birthDate ?birthDate.
?o2 ?p1 ?o1.
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
FILTER ( (?birthYear >= 1800 )) 
  }
GROUP BY ?p1
ORDER BY DESC(?eff)
```
### Liste des propriétés sortantes avec label en anglais
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?p1 (COUNT(*) as ?eff) ?label
WHERE { 
    {
        {dbr:List_of_fashion_designers ?p ?o1.}
        UNION
        {dbr:List_of_List_of_grand_couturiers ?p ?o1.}
        UNION
        {?o1 ?p dbr:Couturier.}
        UNION
        {?o1 ?p dbr:FashionDesigner.}
        UNION
        {?o1 ?p dbr:Fashion_design.}
        UNION
        {?o1 ?p dbr:Haute_couture.}
    }
    ?o1 a dbo:Person;
        dbp:birthDate | dbo:birthDate ?birthDate.
    ?o2 ?p1 ?o1.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
    FILTER (?birthYear >= 1800)
    ?p1 rdfs:label ?label_en . # Ajout de la récupération du libellé de p1 en anglais
    FILTER (LANG(?label_en) = "en") # Filtrer les libellés en anglais
    BIND(str(?label_en) AS ?label) # Convertir le libellé en une chaîne de caractères
}
GROUP BY ?p1 ?label
ORDER BY DESC(?eff)
```
### Liste des propriétés entrantes
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT ?p1 (COUNT(*) as ?eff)
WHERE { 
    {
          {dbr:List_of_fashion_designers ?p ?o1.}
      UNION
          {dbr:List_of_List_of_grand_couturiers ?p ?o1.}
      UNION
          {?o1 ?p dbr:Couturier.}
      UNION
          {?o1 ?p dbr:FashionDesigner.}
      UNION
          {?o1 ?p dbr:Fashion_design.}
      UNION
          {?o1 ?p dbr:Haute_couture.}
    }
?o1 a dbo:Person;
dbp:birthDate | dbo:birthDate ?birthDate;
    ?p1 ?o2.
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
FILTER ( (?birthYear >= 1800 )) 
  }
GROUP BY ?p1
ORDER BY DESC(?eff)
```
### Liste des créateurs de mode/grands couturiers
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?o1  (str(?label) as ?name) ?birthYear
WHERE {
SELECT DISTINCT ?o1 ?birthDate ?birthYear ?label
WHERE { 
  {
          {dbr:List_of_fashion_designers ?p ?o1.}
      UNION
          {dbr:List_of_grand_couturiers ?p ?o1.}
      UNION
          {?o1 ?p dbr:Couturier.}
      UNION
          {?o1 ?p dbr:FashionDesigner.}
      UNION
          {?o1 ?p dbr:Haute_couture.}
  }
  ?o1 a dbo:Person;
    dbp:birthDate | dbo:birthDate ?birthDate;
    rdfs:label ?label.
  BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
    FILTER ( (?birthYear >= 1800
              )
              && LANG(?label) = 'en') 
        }
}
ORDER BY ?birthYear

```

### Liste des occupations
```
PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbp: <http://dbpedia.org/property/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
    SELECT DISTINCT (?o1 AS ?subject_uri) (dbo:occupation as ?property_uri) (?target AS ?object_uri)  (?name as ?label)
    #(COUNT(*) AS ?effectif) 
WHERE {
    SELECT DISTINCT ?o1 ?target (str(?label) as ?name)
    WHERE { 
  {
          {dbr:List_of_fashion_designers ?p ?o1.}
      UNION
          {dbr:List_of_grand_couturiers ?p ?o1.}
      UNION
          {?o1 ?p dbr:Couturier.}
      UNION
          {?o1 ?p dbr:FashionDesigner.}
      UNION
          {?o1 ?p dbr:Haute_couture.}
  }
  ?o1 a dbo:Person;
    dbp:birthDate | dbo:birthDate ?birthDate;
        dbp:occupation | dbo:occupation ?target.
    ?target rdfs:label ?label.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
    FILTER ((?birthYear >= 1800)
              && LANG(?label) = 'en') 
}
ORDER BY ?birthYear
    }
```