## Occupation : Astronaut

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?thing_1 ?birthDate
WHERE { ?thing_1 dbo:occupation dbr:Astronaut .
    OPTIONAL { 
              ?thing_1 dbo:birthYear ?birthDate .
              }
      }
```


## Occupation : Cosmonaut

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?thing_1 ?birthDate
WHERE { ?thing_1 dbo:occupation dbr:Cosmonaut.
    OPTIONAL { 
              ?thing_1 dbo:birthYear ?birthDate .
              }
      }
```

## Occupation : Commercial_astronauts 

Ajouter ou non ? 

## Liste : list_of_astronauts_by_year_of_selection 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?p ?o1 
WHERE { 
  dbr:List_of_astronauts_by_year_of_selection ?p ?o1 .
  ?o1 a dbo:Person .
  }
```

## Effectif de la population astronauts_by_year_of_selection 
* Effectif : 534

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT (COUNT(*) as ?eff)
WHERE { 
 dbr:List_of_astronauts_by_year_of_selection ?p ?o1.
 ?o1 a dbo:Person.
  }
```

## Propriétés sortantes et effectifs 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT ?p1 (COUNT(*) as ?eff)
WHERE { 
 dbr:List_of_cosmonauts ?p ?o1.
 ?o1 a dbo:Person;
    ?p1 ?o2.
  }
 GROUP BY ?p1
 ORDER BY DESC(?eff)
```

* http://dbpedia.org/property/birthDate => 491
* http://dbpedia.org/ontology/birthDate => 481

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT (COUNT(*) as ?eff)
WHERE { 
 dbr:List_of_astronauts_by_year_of_selection ?p ?o1.
 ?o1 a dbo:Person;
  dbp:birthDate ?birthDate.
 BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
 FILTER ( (?birthYear >= 1800
 #            && ?birthYear < 2020
 ) ) 
      }
```

* Effectif : 487

## Alternative avec | 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?o1 ?birthDate ?birthYear
WHERE { 
 dbr:List_of_astronauts_by_year_of_selection ?p ?o1.
 ?o1 a dbo:Person;
  dbp:birthDate | dbo:birthDate ?birthDate.
 BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
 FILTER ( (?birthYear >= 1800
  #          && ?birthYear < 2020 
            ) ) 
      }
 ORDER BY ?birthYear
```

## Astronautes, Cosmonautes 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?o1 ?birthDate ?birthYear
WHERE { 
 {
  {dbr:List_of_astronauts_by_year_of_selection ?p ?o1.}
  UNION
        {?o1 ?p dbr:Astronauts.}
  UNION
        {?o1 ?p dbr:cosmonauts.}
 }
 ?o1 a dbo:Person;
  dbp:birthDate | dbo:birthDate ?birthDate.
 BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
 FILTER ( (?birthYear >= 1800
  #          && ?birthYear < 2020 
            ) ) 
      }
 ORDER BY ?birthYear
```

* Effectif : 506 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT (COUNT(*) as ?effectif)
WHERE {
  SELECT DISTINCT ?o1 ?birthDate ?birthYear
  WHERE { 
    {
          {dbr:List_of_astronauts_by_year_of_selection ?p ?o1.}
  UNION
        {?o1 ?p dbr:Astronauts.}
  UNION
        {?o1 ?p dbr:cosmonauts.}
    }
    ?o1 a dbo:Person;
      dbp:birthDate | dbo:birthDate ?birthDate.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
    FILTER ( (?birthYear >= 1800
       #         && ?birthYear < 2020 
                ) ) 
          }
  }
```

## Même effectif avec les labels 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT (COUNT(*) as ?effectif)
WHERE {
  SELECT DISTINCT ?o1 ?birthDate ?birthYear ?label
  WHERE { 
    {
          {dbr:List_of_astronauts_by_year_of_selection ?p ?o1.}
  UNION
        {?o1 ?p dbr:Astronauts.}
  UNION
        {?o1 ?p dbr:cosmonauts.}
    }
    ?o1 a dbo:Person;
      dbp:birthDate | dbo:birthDate ?birthDate;
      rdfs:label ?label.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
    FILTER ( (?birthYear >= 1800
          #      && ?birthYear < 2020 
              )
                && LANG(?label) = 'en') 
          }
  }
```

## Liste des propriétés sortantes 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT ?p1 (COUNT(*) as ?eff)
WHERE { 
    {
         {dbr:List_of_astronauts_by_year_of_selection ?p ?o1.}
  UNION
        {?o1 ?p dbr:Astronauts.}
  UNION
        {?o1 ?p dbr:cosmonauts.}   
    }
 ?o1 a dbo:Person;
 dbp:birthDate | dbo:birthDate ?birthDate;
    ?p1 ?o2.
 BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
 FILTER ( (?birthYear >= 1800  )) 
  }
 GROUP BY ?p1
 ORDER BY DESC(?eff)
```

## Liste des propriétés entrantes 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT ?p1 (COUNT(*) as ?eff)
WHERE { 
    {
         {dbr:List_of_astronauts_by_year_of_selection ?p ?o1.}
  UNION
        {?o1 ?p dbr:Astronauts.}
  UNION
        {?o1 ?p dbr:cosmonauts.} 
    }
 ?o1 a dbo:Person;
 dbp:birthDate | dbo:birthDate ?birthDate.
 ?o2 ?p1 ?o1.
 BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
 FILTER ( (?birthYear >= 1800  )) 
  }
 GROUP BY ?p1
 ORDER BY DESC(?eff)
```

## Liste des astronautes, cosmonautes 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?o1  (str(?label) as ?name) ?birthYear
WHERE {
 SELECT DISTINCT ?o1 ?birthDate ?birthYear ?label
 WHERE { 
  {
        {dbr:List_of_astronauts_by_year_of_selection ?p ?o1.}
  UNION
        {?o1 ?p dbr:Astronauts.}
  UNION
        {?o1 ?p dbr:cosmonauts.} 
  }
  ?o1 a dbo:Person;
    dbp:birthDate | dbo:birthDate ?birthDate;
    rdfs:label ?label.
  BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
  FILTER ( (?birthYear >= 1800
  #            && ?birthYear < 2020 
              )
              && LANG(?label) = 'en') 
        }
 }
 ORDER BY ?birthYear
```

## Listes des propriétés (codes avec notes)
```
PREFIX dbr: <http://dbpedia.org/resource/>
 PREFIX dbo: <http://dbpedia.org/ontology/>
 SELECT ?p1 (COUNT(*) as ?eff) ('     ' AS ?notes)
 WHERE { 
    {
         {dbr:List_of_astronauts_by_year_of_selection ?p ?o1.}
  UNION
        {?o1 ?p dbr:Astronauts.}
  UNION
        {?o1 ?p dbr:cosmonauts.}   
    }
 ?o1 a dbo:Person;
 dbp:birthDate | dbo:birthDate ?birthDate;
    ?p1 ?o2.
 BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
 FILTER ( (?birthYear >= 1800  )) 
  }
 GROUP BY ?p1
 ORDER BY DESC(?eff)
```