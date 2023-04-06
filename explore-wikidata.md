
## Queries for enriching existing data

Federated queries to be executed on [the SPARQL endpoint of the project's repository](https://sparql.geovistory.org/api_v1_project_153).


### owl:sameAs entities

Result: 3456 on April 4th, 2023

```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX xml: <http://www.w3.org/XML/1998/namespace>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX time: <http://www.w3.org/2006/time#>
PREFIX ontome: <https://ontome.net/ontology/>
PREFIX geov: <http://geovistory.org/resource/>

SELECT ?subject ?dburi ?extUri
# (COUNT(*) as ?eff)
WHERE  {

  ?subject a ontome:c21 ;
  owl:sameAs ?dburi.
  
  { SERVICE <https://dbpedia.org/sparql> {
 ?dburi owl:sameAs ?extUri.
    FILTER (CONTAINS(STR(?extUri), 'wikidata'))
} 
}
}
LIMIT 10
```


### Some entities have an issue: too many properties

9 such entities on 6 April 2023 : they need a specific treatment
 
```SPARQL
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX xml: <http://www.w3.org/XML/1998/namespace>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX time: <http://www.w3.org/2006/time#>
PREFIX ontome: <https://ontome.net/ontology/>
PREFIX geov: <http://geovistory.org/resource/>

SELECT ?subject (COUNT(*) AS ?eff)
# (COUNT(*) as ?eff)
WHERE  {

  ?subject a ontome:c21 ;
  owl:sameAs ?dburi.
  
  { SERVICE <https://dbpedia.org/sparql> {
 ?dburi owl:sameAs ?extUri.
    FILTER (CONTAINS(STR(?extUri), 'wikidata.org/entity'))
} 
}
}
GROUP BY ?subject
HAVING (?eff > 1) 
ORDER BY DESC(?eff)
LIMIT 50
```


