# Premier code 
> SELECT DISTINCT ?astronaute ?nom ?nationalité
> WHERE {
>   ?astronaute a dbo:Astronaut ;
>               foaf:name ?nom ;
>               dbo:nationality ?nationalité .
> }
> LIMIT 100
