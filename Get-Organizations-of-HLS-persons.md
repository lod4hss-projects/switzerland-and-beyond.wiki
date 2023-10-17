Looking at the data, porperties (and paths) linking persons and organizations have been found:

- https://www.wikidata.org/wiki/Property:P39 (Position held) => https://www.wikidata.org/wiki/Q4164871 (Position) => https://www.wikidata.org/wiki/Property:P361 (Part of) => https://www.wikidata.org/wiki/Q43229 (Organization)

- https://www.wikidata.org/wiki/Property:P108 (Employer) => https://www.wikidata.org/wiki/Q43229 (Organization)

- https://www.wikidata.org/wiki/Property:P69 (Educated at) => https://www.wikidata.org/wiki/Q43229 (Organization)

- https://www.wikidata.org/wiki/Property:P463 (Member of) => https://www.wikidata.org/wiki/Q43229 (Organization)



Hence the request to fetch (on https://dbpedia.org/sparql/) them:

```sparql
    SELECT ?uri_person ?uri_personLabel ?uri_employer ?uri_employerLabel ?uri_institution ?uri_institutionLabel ?uri_organization ?uri_organizationLabel ?uri_organization2 ?uri_organization2Label
    WHERE {
        ?uri_person wdt:P31 wd:Q5 .
        ?uri_person wdt:P902 ?hls_id .
                           
        optional {
            ?uri_person wdt:P108 ?uri_employer .
            ?uri_employer wdt:P31 wd:Q43229 .
        }
                       
        optional {           
            ?uri_person wdt:P69 ?uri_institution .
            ?uri_institution wdt:P31 wd:Q43229 .
        }
                       
        optional {           
            ?uri_person wdt:P463 ?uri_organization .
            ?uri_organization wdt:P31 wd:Q43229 .
        }

        optional {
            ?uri_person wdt:P39 ?position .
            ?position wdt:P361 ?uri_organization2 .
            ?uri_organization2 wdt:P31 wd:Q43229 .
        }

        SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
    }
```