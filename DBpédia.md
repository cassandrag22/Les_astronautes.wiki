### Premier code 
`SELECT DISTINCT ?astronaute ?nom ?nationalité
WHERE {
  ?astronaute rdf:type <http://dbpedia.org/class/yago/Astronaut109795677> ;
              foaf:name ?nom ;
              dbo:nationality ?nationalité .
}
LIMIT 100`

Résultats : Il ne me sort qu'un tableau vide


### Deuxième code 
``PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>`
`PREFIX dbo: <http://dbpedia.org/ontology/>`

`SELECT ?astronaute`
`WHERE {`
   `?astronaute a dbo:Person .`
`}`
`LIMIT 100`
`

Résultat : j'ai une liste d'URL pour aller sur les pages des astronautes 