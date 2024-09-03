# Propriétés retenues pour répondre aux questions 

## Nationalité 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) (STR(?target) AS ?text_value) 
WHERE {
SELECT DISTINCT ?o1 ?target 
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
    dbp:nationality | dbo:nationality ?target.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
        }
ORDER BY ?birthYear
}
```

## Nationalité - Code nettoyé 

``` 
SELECT DISTINCT (?o1 AS ?subject_uri) ?text_value
WHERE {
SELECT DISTINCT ?o1 ?text_value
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
dbo:nationality ?target.
?target rdfs:label ?text_value
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
FILTER ( lang(?text_value) = "en" )
}
ORDER BY ?birthYear
}
```

## Missions

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) (STR(?target) AS ?text_value)  
WHERE {
SELECT DISTINCT ?o1 ?target 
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
    dbp:mission | dbo:mission | dbp:crewMembers | dbo:crewMemberes ?target.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
        }
ORDER BY ?birthYear
}
```

## Statut 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) (STR(?target) AS ?text_value) 
WHERE {
SELECT DISTINCT ?o1 ?target 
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
    dbp:status | dbo:status ?target.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
        }
ORDER BY ?birthYear
}
```

## Sélection et année de sélection 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) (STR(?target) AS ?text_value) 
WHERE {
SELECT DISTINCT ?o1 ?target 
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
    dbp:selection | dbo:selection ?target.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
        }
ORDER BY ?birthYear
}
```
## Occupation 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) (STR(?target) AS ?text_value)  
WHERE {
SELECT DISTINCT ?o1 ?target 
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
    dbp:occupation | dbo:occupation ?target.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
        }
ORDER BY ?birthYear
}
```
## Ecole / almaMater

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) (STR(?target) AS ?text_value) 
WHERE {
SELECT DISTINCT ?o1 ?target 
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
    dbp:almaMater| dbo:almaMater ?target.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
        }
ORDER BY ?birthYear
}
```

## Nom / Prénom / Année de naissance / Nationalité / Genre

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT DISTINCT ?o1 
                (STRBEFORE(STR(?label), " ") AS ?firstName) 
                (STRAFTER(STR(?label), " ") AS ?lastName)
                ?birthYear 
                (STR(?nationality) AS ?nationality)
                (STR(?genderLabel) AS ?gender)
WHERE {
  { 
    { dbr:List_of_astronauts_by_year_of_selection ?p ?o1. }
    UNION
    { ?o1 ?p dbr:Astronauts. }
    UNION
    { ?o1 ?p dbr:cosmonauts. } 
  }
  ?o1 a dbo:Person;
      rdfs:label ?label;
      dbp:birthDate | dbo:birthDate ?birthDate.
      
  # Extraction de la nationalité
  OPTIONAL {
    ?o1 dbo:nationality ?nationalityTarget.
    ?nationalityTarget rdfs:label ?nationality.
    FILTER (lang(?nationality) = "en")
  }

  # Extraction du genre
  OPTIONAL {
    ?o1 dbo:gender ?gender.
    ?gender rdfs:label ?genderLabel.
    FILTER(LANG(?genderLabel) = "en")
  }

  BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
  
  FILTER (LANG(?label) = 'en')
}
ORDER BY ?birthYear
```
## Temps dans l'espace en secondes

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) (STR(?target) AS ?text_value) 
WHERE {
SELECT DISTINCT ?o1 ?target 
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
    dbp:spaceTime| dbo:spaceTime ?target.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
        }
ORDER BY ?birthYear
}
```


