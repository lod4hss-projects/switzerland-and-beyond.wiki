## HLS Opendata

On this page are listed the different files that can be downloaded, an notably the:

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






