
## Queries for enriching existing data



### owl:sameAs entities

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

SELECT  ?dburi ?extUri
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
