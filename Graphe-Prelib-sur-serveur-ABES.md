# Graphe

Version 1, créé le 2 novembre 2022, URI: https://dataforhumanities.org/sparql-endpoint/prelib-v1 à partir du fichier: 


# Requêtes SPARQL


```  sparql
SELECT ?class (COUNT(*) AS ?eff) 
WHERE {GRAPH <https://dataforhumanities.org/sparql-endpoint/prelib-v1> {?s a ?class}}
GROUP BY ?class
ORDER BY DESC(?eff)
```



