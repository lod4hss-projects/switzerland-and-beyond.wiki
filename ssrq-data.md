The ssrq folder contains a current (March of 2023) output of the SSRQ/Swiss Law Sources Collection indices.

**persons_X.xml**:
The data focuses on pre-modern persons (some of them already part of the HLS data set, links to the HLS-ID should be provided and allow for linking to wikidata) as well as modern and pre-modern places.

Linking to HLS data is provided in
`<rdf:Description>`
        `<pers:id>11595</pers:id>`
        `<pers:type>HLS</pers:type>`
      `</rdf:Description>`
ID points to HLS-id (in the example, see [https://hls-dhs-dss.ch/de/articles/**0**11595/2010-01-18/](https://hls-dhs-dss.ch/de/articles/011595/2010-01-18/) --> watch out for the missing "0".

SSRQ ids should be kept, if possible (allows for later checking).

**places.xml**:
Contains places mentioned in SSRQ sources (not only Switzerland), including spelling variations.

In <bibl> block, references (in the sense of "same as") refer to external sources, incl. HLS and GND.

Example:
`<bibl>
      <idno type="HLS">11595</idno>
      <idno type="TGN">fehlt</idno>
      <idno type="GND">104405929X</idno>
      <idno type="ortsnamen.ch">803387664</idno>
    </bibl>`

No geo coordinates provided (directly, could be derived via HLS/GND/ortsnamen.ch).

_Discuss priority._

**keywords_lemmas.XML**:
- not our focus at the moment



To be further elaborated (by TH).