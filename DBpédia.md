### Premier code 
`SELECT DISTINCT ?astronaute ?nom ?nationalité
WHERE {
  ?astronaute rdf:type <http://dbpedia.org/class/yago/Astronaut109795677> ;
              foaf:name ?nom ;
              dbo:nationality ?nationalité .
}
LIMIT 100`

Résultat : Il ne me sort qu'un tableau vide


### Deuxième code 
`PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dbo: <http://dbpedia.org/ontology/>

SELECT DISTINCT ?s
WHERE {
   ?s rdf:type dbo:Person ;
      dbo:occupation ?occupation .
   FILTER (CONTAINS(UCASE(STR(?occupation)), "ASTRONAUT"))
}
LIMIT 100
`

Résultat : j'obtiens une liste d'astronautes
