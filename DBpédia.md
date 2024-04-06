### Premier code 
`SELECT DISTINCT ?astronaute ?nom ?nationalité
WHERE {
  ?astronaute rdf:type <http://dbpedia.org/class/yago/Astronaut109795677> ;
              foaf:name ?nom ;
              dbo:nationality ?nationalité .
}
LIMIT 100`

Résultat : Il ne me sort qu'un tableau vide
