## HLS Opendata

On this page are listed different files that can be downloaded, an notably the:

* [GND Beacon file](https://hls-dhs-dss.ch/download/OpenDataFiles/WebHome/BEACON-GND-HLS.txt?rev=1.60) (26274 entries - upload date: 03/04/2023)
* [VIAF Beacon file](https://hls-dhs-dss.ch/download/OpenDataFiles/WebHome/BEACON-VIAF-HLS.txt?rev=1.60) (22211 entries - upload date: 03/04/2023)

License: CC-0

Format: [BEACON](https://meta.wikimedia.org/wiki/Dynamic_links_to_external_resources)

### Finding the HLS entries in Wikidata

For instance, consider this entry: "1049972503|Acklin, Peter (1821 - 1879)|http://hls-dhs-dss.ch/articles/003742/"

You can look for this ID number 1049972503 in Wikidata and you'll reach this page:  [Peter Acklin (Q78056619)](https://www.wikidata.org/wiki/Q78056619)

With this query you'll find th outgoing properties of P. Acklin in Wikidata:
```SPARQL
SELECT ?p ?item ?itemLabel WHERE {
  wd:Q78056619 ?p ?item
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
``` 
You'll find relevant properties having the meaning of generic _owl:sameAs_ but expressed with Wikidata properties: 
* [wdt:P902](http://www.wikidata.org/prop/direct/P902) 003742 : 
identifier in HDS/HLS/DHS/DSS: Historical Dictionary of Switzerland (Q642074)
* [wdt:P1871](http://www.wikidata.org/prop/direct/P1871) cnp02100504 : identifier in the Consortium of European Research Libraries Thesaurus (CERL)
* [wdt:P227](http://www.wikidata.org/prop/direct/P227)	1049972503 : GND ID 
* [wdt:P214](http://www.wikidata.org/prop/direct/P214)	308191123 : VIAF ID


With this query you learn that on 5 April 2023 there are **34810** HLS entities in Wikidata:

```SPARQL
SELECT (count(*) as ?freq)
WHERE {
  ?s wdt:P902 ?item
}
```


With this query you learn that there are 1481 classes or types of individuals, the most frequent being humans, municipalities, families and villages:

```SPARQL
SELECT ?type ?typeLabel (count(*) as ?freq)
WHERE {
  ?s wdt:P902 ?item;
     wdt:P31 ?type.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
GROUP BY ?type ?typeLabel
ORDER BY DESC(?freq)
```
The first senven lines:

type | typeLabel | freq
-- | -- | --
wd:Q5 | human | 23825
wd:Q70208 | municipality of Switzerland | 3286
wd:Q8436 | family | 2350
wd:Q685309 | former municipality of Switzerland | 1242
wd:Q532 | village | 746
wd:Q486972 | human settlement | 311
wd:Q13417114 | noble family | 218



###  Get all the properties of humans with counts

Families

```SPARQL
SELECT ?p (count(*) as ?freq) ?propLabel
WHERE {
  ?s wdt:P902 ?item;
     wdt:P31 wd:Q13417114; # family
     ?p ?o.
   FILTER(!CONTAINS(STR(?p), "prop/P") && !CONTAINS(STR(?p), "prop/direct-n"))    
  OPTIONAL {?prop wikibase:directClaim ?p . ?prop rdfs:label ?propLabel.  filter(lang(?propLabel) = "en")}.
}
GROUP BY ?p ?propLabel
ORDER BY DESC(?freq)
```
Humans (time-out risk)
```SPARQL
SELECT ?p (count(*) as ?freq) ?propLabel
WHERE {
  ?s wdt:P902 ?item;
     wdt:P31 wd:Q5; # family
     ?p ?o.
   FILTER(!CONTAINS(STR(?p), "prop/P") && !CONTAINS(STR(?p), "prop/direct-n"))    
  OPTIONAL {?prop wikibase:directClaim ?p . ?prop rdfs:label ?propLabel.  filter(lang(?propLabel) = "en")}.
}
GROUP BY ?p ?propLabel
ORDER BY DESC(?freq)
```
