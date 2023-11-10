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

**tags //pers:**

**_addname_**:
Contains an additional name component (name suffix).
Examples: «Meier von Altstätten», «der Ältere».

**_birth_**:
Date or year of birth of a person.
Within the organization view on the SSRQ website, the first_mention and birth tags are merged in the person table, with birth being specifically denoted by the * symbol.

**_death_**:
Date or year of birth death of a person.
Within the organization view on the SSRQ website, the last_mention and death tags are merged in the person table, with death being specifically denoted by the † symbol.

**_family_**:
Contains all information about an organization (for the different types of organizations, see org_type).

**_feast_day_**:
Date of a saint's day.

**_first_mention_**:
First mention of an organization or a person in the source material.
Within the organization view on the SSRQ website, the first_mention and birth tags are merged in the person table, with birth being specifically denoted by the * symbol.

**_forename_**:
Forenames (first names/baptismal names).
Is always given. NN (non nominant) serves as a substitute for missing forenames.

**_genname_**:
Contains a roman numeral used to distinguish otherwise similar names (nobles of the same family, rulers, etc.).
Attention: «der Jüngere» or «der Ältere» have been tagged as addname.

**_hist_**:
Contains tags that describe the history of the XML (date, user, etc.)

**_last_mention_**:
Last mention of an organization or a person in the source material.
Within the organization view on the SSRQ website, the last_mention and death tags are merged in the person table, with death being specifically denoted by the † symbol.

**_marital_status_**:
This status indicates whether a person was married («m»), unmarried («s») or part of the clergy («p»).
Within the person view on the SSRQ website, ⚭ stands for married, * represents unmarried, and Geistl. signifies part of the clergy.
Women who married during their lifetime and changed their last names as a result are recorded under both standard names, thus appearing once as unmarried and once as married. The same applies to individuals who, over the course of their lives, entered the clergy and accordingly changed their status.

**_namelink_**:
Contains a connecting phrase or link used within a name (attached to a place of origin/a place).
Examples: «de», «von», «da».

**_org_type_**:
Defines the type of organization.
Organizations include:
Bevölkerungsgruppe
Bruderschaft
Bürgermeister und Rat
Bürgerschaft
Eidgenossenschaft bzw. Gruppe von eidgenössischen Orten
Eigentümerschaft
Familie
Heiligenverband/Heiligengruppe
Herrschaftsverband
Kirchgenossenschaft/Pfarrei
Klosterkonvent
Kommission
Handelsgesellschaft
Nachbarschaft
Nutzungsgemeinschaft
Orden
Rat
Schützengesellschaft
Stiftung
Steuergenossenschaft
Zunft

**_location_**:
Relates to an entry concerning a person's place of residence or place of origin.

**_rolename_**:
Contains a name component which indicates that the referent has a particular role or position in society, such as a title.
Examples: «Graf», «Ritter», «Doktor».

**_sex_**:
Gender of a person, with the value 1 denoting male and the value 2 representing female.

**_surname_**:
Contains a family (inherited) name, as opposed to a given, baptismal, or nick name.
Is always given. NN (non nominant) serves as a substitute for missing surnames.
Abbots can adopt the name of their monastery as their surname (e.g. Wernher Pfäfers).


**List of all //pers: tags**

addname 
addnames
alias
auntOf
bailBondsmanOf
birth 
births
brotherInLawOf
citizenOf
courtierOf
cousinOf
date
death 
deaths
denouncedDuringTheTrialOf
description
divorceeOf
doubtful_reading
employeeOf
employerOf
engagedTo
family
fatherInLawOf
fatherOf
feast_day
first_mention 
first_mentions
forename 
genname 
gennames
godFatherOf
grandfatherOf
grandmotherOf
guardianOf
halfBrotherOf
hist
id
is
isOrig
judgeAtTheTrialOf
landlordOf
lang
last_mention 
last_mentions
location 
marital_status
marital_statuses
memberOf
motherInLawOf
motherOf
name
namelink 
nationalOf
neighbourOf
notaryAtTheTrialOf
occupation
occurence
org_id
org_type 
org_var_id
origin
ownerOf
page
person
procuratorInTheTrialAgainst
project
property_type
prosecutionWitnessAtTheTrialOf
refs
relativeOf
remark
remark_update
residence 
rolename 
rolenames
sex
sexPartnerOf
siblingOf
sisterInLawOf
spouseOf
sub_type
surname 
title
type
uncleOf
url
username
var_id
victimAtTheTrialOf
volume
witnessAtTheTrialO
