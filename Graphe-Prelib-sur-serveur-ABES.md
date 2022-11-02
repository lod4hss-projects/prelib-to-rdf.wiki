# Graphe créé ...


# Requêtes SPARQL


<code sparql>
select ?class (count(*) as ?eff) 
where {graph <https://dataforhumanities.org/sparql-endpoint/prelib-v1> {?s a ?class}}
group by ?class
order by desc(?eff)
</code>