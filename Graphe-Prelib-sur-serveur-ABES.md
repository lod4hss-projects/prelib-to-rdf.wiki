# Graphe

Version 1, créé le 2 novembre 2022, URI: https://dataforhumanities.org/sparql-endpoint/prelib-v1 à partir du fichier: 


# Requêtes SPARQL

## Graphes accessibles sur le serveur

``` sparql
select ?g (count(*) as ?eff) 
where {graph ?g {?s ?p ?o}} 
group by ?g
order by desc(?eff)
```

## Classes et effectif des instances dans le graphe Prelib
```  sparql
SELECT ?class (COUNT(*) AS ?eff) 
WHERE {GRAPH <https://dataforhumanities.org/sparql-endpoint/prelib-v1> {?s a ?class}}
GROUP BY ?class
ORDER BY DESC(?eff)
```



