### Une fiche de créateur de monde dans DBPedia (données structurées)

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
    
-   Cette requête liste 324 créateurs de mode (4  décembre 2023), le maximum des effectifs avec cette approche
    
    ```
    PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    PREFIX dbp: <http://dbpedia.org/property/>
    SELECT (COUNT(*) as ?effectif)
    WHERE { ?thing_1 dbo:occupation dbr:Fashion_designer .
          }
    ```