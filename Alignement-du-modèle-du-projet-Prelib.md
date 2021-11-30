<div class="section content">

<div class="page-header" style="border-color: #ff0000">

# Alignement du modèle du projet de recherche en littérature de langue bretonne

</div>

<div class="metadata-description">

Base de données permettant la consultation et le traitement de données
concernant les acteurs du domaine de la littérature de langue bretonne
des origines à nos jours. Cette base est réalisée à partir
d’informations factuelles figurant dans des ouvrages (histoires de la
littérature, anthologies, ouvrages scientifiques, mémoires, thèses
etc.), des fonds d’archives (État civil, fonds d’archives de personnes
ou d’institutions, correspondances etc.), des paratextes (dédicaces,
préfaces, illustrations, liste d’abonnés, listes de financeurs etc.),
des relevés divers (participation à des périodiques, lauréats de prix
littéraires etc.). L’horizon des informations potentiellement
implémentables n’étant pas borné, l’enrichissement de la base, le
comblement des lacunes et l’affinement de la granulométrie des
informations se font progressivement, sans restreindre pour autant
l’accès aux données déjà exploitables.

Responsables de la base de données : Nelly Blanchard, Jean-Baptiste
Pressac, Mannaig Thomas (CRBC)

</div>

Data license: [Licence Ouverte
version 2.0](https://www.etalab.gouv.fr/wp-content/uploads/2017/04/ETALAB-Licence-Ouverte-v2.0.pdf)

### \[Form deleted\]

<div class="db-table">

## [prelib\_airegeographique](https://crbc-dataset.huma-num.fr/prelib/prelib_airegeographique)

*id, nom, wikidata*

39 rows

</div>

<div class="db-table">

## [prelib\_appellationcollectif](https://crbc-dataset.huma-num.fr/prelib/prelib_appellationcollectif)

*id, appellation, forme, collectif\_id, langue\_id*

469 rows

Alignement proposé: [sdh:C11 Appellation in a
Language](https://ontome.net/class/365)

</div>

<div class="db-table">

## [prelib\_appellationpersonne](https://crbc-dataset.huma-num.fr/prelib/prelib_appellationpersonne)

*id, appellation, alias, forme, langue\_id, personne\_id*

3,425 rows

Alignement proposé: [sdh:C11 Appellation in a
Language](https://ontome.net/class/365)

</div>

<div class="db-table">

## [prelib\_batiment](https://crbc-dataset.huma-num.fr/prelib/prelib_batiment)

*id, nom, wikidata, aire\_geographique\_id, departement\_id, pays\_id,
ville\_id*

15 rows

Alignement proposé: [sdh:C17 Construction](https://ontome.net/class/441)

</div>

<div class="db-table">

## [prelib\_collaborerevue](https://crbc-dataset.huma-num.fr/prelib/prelib_collaborerevue)

*id, fonction\_id, personne\_id, revue\_id*

1,339 rows

  - Une revue est un collectif de personnes (crm:E74 Group) éditant une
    revue entendue au sens de collection de livraisons (ou numéros)
    – frbr:F18 Serial Work
  - **Question**: faut-il entendre cette collaboration comme une
    appartenance, avec un rôle, ou comme une activité (phase) ?
  - [sdh-so:C1 Social Quality of an Actor](https://ontome.net/class/213)
    ?
  - [sdh-so:C13 Social Actor Embodiment](https://ontome.net/class/697) ?

</div>

<div class="db-table">

## [prelib\_collectif](https://crbc-dataset.huma-num.fr/prelib/prelib_collectif)

*id, nom, annee\_creation, annee\_dissolution, type\_collectif\_id,
wikidata, ark\_bnf, idref, isni, viaf*

800 rows

**crm:E74 Group**   

<div class="alignment">



| Original            | Alignment                                                            | Notes                                                                                                     |
| ------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| id                  |                                                                      |                                                                                                           |
| nom                 | rdfs:label                                                           |                                                                                                           |
| annee\_creation     | crm:E66 Formation → crm:P95 has formed (was formed by)               |                                                                                                           |
| annee\_dissolution  | crm:E68 Dissolution → crm:P99 dissolved (was dissolved by)           |                                                                                                           |
| type\_collectif\_id | crm-sup:P7 has group type (is group type of) → crm-sup:C9 Group type | Cf. le vocabulaire dans [OntoME-Opentheso](https://ontomeopentheso.mom.fr) \> SDHSS Generic \> Group Type |
| wikidata            | owl:sameAs                                                           |                                                                                                           |
| ark\_bnf            |                                                                      |                                                                                                           |
| idref               |                                                                      |                                                                                                           |
| isni                |                                                                      |                                                                                                           |
| viaf                |                                                                      |                                                                                                           |



</div>

</div>

<div class="db-table">

## [prelib\_collectifecritoeuvre](https://crbc-dataset.huma-num.fr/prelib/prelib_collectifecritoeuvre)

*id, date\_ecriture, collectif\_id, fonction\_id, oeuvre\_id*

7 rows

**Question**: pas clair le sens au vu des données

</div>

<div class="db-table">

## [prelib\_departement](https://crbc-dataset.huma-num.fr/prelib/prelib_departement)

*id, nom, wikidata*

46 rows

**Alignement proposé** : [sdh:C13 Geographical Place](https://ontome.net/class/363)

</div>

<div class="db-table">

## [prelib\_deplacement](https://crbc-dataset.huma-num.fr/prelib/prelib_deplacement)

*id, destination, mois\_debut, annee\_debut, mois\_fin, annee\_fin*

90 rows

**Alignement proposé**: [sdh:C15 Geographical Location of a Physical
Thing](https://ontome.net/class/212)

**Question**:il faudra créer les lieux

</div>

<div class="db-table">

## [prelib\_ecritoeuvre](https://crbc-dataset.huma-num.fr/prelib/prelib_ecritoeuvre)

*id, date\_ecriture, fonction\_id, oeuvre\_id, personne\_id*

4,851 rows

</div>

<div class="db-table">

## [prelib\_editeoeuvre](https://crbc-dataset.huma-num.fr/prelib/prelib_editeoeuvre)

*id, edition\_id, collectif\_id*

2,406 rows

</div>

<div class="db-table">

## [prelib\_editerevue](https://crbc-dataset.huma-num.fr/prelib/prelib_editerevue)

*id, revue\_id, collectif\_id*

29 rows

</div>

<div class="db-table">

## [prelib\_edition](https://crbc-dataset.huma-num.fr/prelib/prelib_edition)

*id, titre, annee\_publication, annee\_publication\_notes, sudoc,
isbn\_10, isbn\_13, wikidata, ark\_bnf*

2,647 rows

</div>

<div class="db-table">

## [prelib\_editiongraphie](https://crbc-dataset.huma-num.fr/prelib/prelib_editiongraphie)

*id, edition\_id, graphie\_id*

296 rows

</div>

<div class="db-table">

## [prelib\_editionprix](https://crbc-dataset.huma-num.fr/prelib/prelib_editionprix)

*id, edition\_id, prix\_id, annee*

19 rows

**Remarque** : raccourci d'une personne ayant reçu un prix pour une œuvre.

</div>

<div class="db-table">

## [prelib\_estdedicacea](https://crbc-dataset.huma-num.fr/prelib/prelib_estdedicacea)

*id, oeuvre\_id, personne\_id*

458 rows

**Remarque** : on considére qu'il s'agit d'une dédicace imprimée.

**Alignement proposé** : [sdh-int:C2 Expression portion](https://ontome.net/class/74)

[**en cours**]
| Original            | Alignement                                                           | Notes |
| ------------------- | -------------------------------------------------------------------- | ------------------------ |
| id                  |                                                                      ||
|oeuvre_id            |frbroo:F2 Expression                                                  ||
|personne_id          |crm:E21 Person                                                        ||
|                     |                             ||

</div>

<div class="db-table">

## [prelib\_estdedicaceacollectif](https://crbc-dataset.huma-num.fr/prelib/prelib_estdedicaceacollectif)

*id, collectif\_id, oeuvre\_id*

2 rows

</div>

<div class="db-table">

## [prelib\_etudes](https://crbc-dataset.huma-num.fr/prelib/prelib_etudes)

*id, intitule, etablissement, annee\_debut\_etudes, annee\_fin\_etudes,
ordre, diplome, personne\_id, qualite\_id, groupe\_id, batiment\_id,
ville\_id, departement\_id, pays\_id, aire\_geographique\_id*

399 rows

</div>

<div class="db-table">

## [prelib\_faitundeplacement](https://crbc-dataset.huma-num.fr/prelib/prelib_faitundeplacement)

*id, deplacement\_id, personne\_id*

108 rows

</div>

<div class="db-table">

## [prelib\_fonctioncollaborerevue](https://crbc-dataset.huma-num.fr/prelib/prelib_fonctioncollaborerevue)

*id, nom*

36 rows

</div>

<div class="db-table">

## [prelib\_fonctionecritoeuvre](https://crbc-dataset.huma-num.fr/prelib/prelib_fonctionecritoeuvre)

*id, nom, code\_idref*

19 rows

</div>

<div class="db-table">

## [prelib\_graphie](https://crbc-dataset.huma-num.fr/prelib/prelib_graphie)

*id, nom*

8 rows

</div>

<div class="db-table">

## [prelib\_langue](https://crbc-dataset.huma-num.fr/prelib/prelib_langue)

*id, nom, code\_iso\_639\_3, wikidata*

31 rows

</div>

<div class="db-table">

## [prelib\_manuscrit](https://crbc-dataset.huma-num.fr/prelib/prelib_manuscrit)

*id, titre*

4 rows

</div>

<div class="db-table">

## [prelib\_manuscritcollectif](https://crbc-dataset.huma-num.fr/prelib/prelib_manuscritcollectif)

*id, cote, manuscrit\_id, collectif\_id, annee\_debut\_detention,
annee\_fin\_detention, jour\_debut\_detention, jour\_fin\_detention,
mois\_debut\_detention, mois\_fin\_detention*

4 rows

</div>

<div class="db-table">

## [prelib\_manuscritoeuvre](https://crbc-dataset.huma-num.fr/prelib/prelib_manuscritoeuvre)

*id, jour, mois, annee, manuscrit\_id, oeuvre\_id, original*

4 rows

</div>

<div class="db-table">

## [prelib\_oeuvre](https://crbc-dataset.huma-num.fr/prelib/prelib_oeuvre)

*id, titre, descriptif, wikidata, ark\_bnf*

4,157 rows

**Alignement proposé** : [frbroo:F2 Expression](https://ontome.net/class/218)<br>
**Question** : pour lier la langue à l'expression, les recommandations du FRBR sont d'instancier les objets à la fois à F2 Expression et à E33 Linguistic Object, ces deux classes étant des E73 Information Object.

</div>

<div class="db-table">

## [prelib\_oeuvre\_langue](https://crbc-dataset.huma-num.fr/prelib/prelib_oeuvre_langue)

*id, langue\_id, oeuvre\_id*

4,303 rows

**Alignement proposé** : [crm:E56 Language](https://ontome.net/class/54)

| Original            | Alignement                                                           | Notes |
| ------------------- | -------------------------------------------------------------------- | ------------------------ |
| id                  |                                                                      ||
|langue_id            |crm:E56 Language                                                      ||
|oeuvre_id            |frbroo:F2 Expression                                                  | En tant que crm:E33 Linguistic Object |
|                     |crm:E33 crm:P72 has language crm:E56                                  ||

**Question** : Quelle différence avec la table prelib_oeuvrelangue ?

</div>

<div class="db-table">

## [prelib\_oeuvre\_types](https://crbc-dataset.huma-num.fr/prelib/prelib_oeuvre_types)

*id, oeuvre\_id, typeoeuvre\_id*

2,791 rows

**Alignement proposé** : [sdh-type:C6 Expression Type](https://ontome.net/class/454)

</div>

<div class="db-table">

## [prelib\_oeuvreedition](https://crbc-dataset.huma-num.fr/prelib/prelib_oeuvreedition)

*id, edition\_id, oeuvre\_id*

2,675 rows

**Alignement proposé** : [frbroo:F3 Manifestation Product Type](https://ontome.net/class/219)

</div>

<div class="db-table">

## [prelib\_oeuvrelangue](https://crbc-dataset.huma-num.fr/prelib/prelib_oeuvrelangue)

*id, langue\_id, oeuvre\_id*

4,367 rows

**Question** : Quelle différence avec la table prelib_oeuvre_langue ?

</div>

<div class="db-table">

## [prelib\_oeuvreoeuvre](https://crbc-dataset.huma-num.fr/prelib/prelib_oeuvreoeuvre)

*id, oeuvre\_inspiree\_id, oeuvre\_originale\_id,
type\_relation\_oeuvres\_id*

283 rows

**Alignement proposé** : [frbroo:F2 Expression](https://ontome.net/class/218)<br>

| Original                   | Alignement                            | Notes |
| -------------------------- | ------------------------------------- | ------------------------ |
| id                         |                                       ||
|oeuvre_inspiree_id          |frbroo:F2 Expression                   ||
|oeuvre_originale_id         |frbroo:F2 Expression                   || 
|type_relation [traduction]  |F2 crm:P73 has translation F2          | F2 en tant que crm:E33 Linguistic Object |
|type_relation [adaptation]  || pas de propriété directe pour relier deux F2. On pourrait imaginer une sous propriété de frbroo:R2 is derivative of|
|type_relation [réédition]   ||**Problème conceptuel** : la réédition est celle de l'édition (prelib_edition) et non celle de l'expression (prelib_oeuvre)|
|type_relation [réponse, critique] |F2 crm:P67 refers to F2          | Pour le type, la recommandation est d'utiliser une propriété de propriété. Sinon on pourrait imaginer des sous-propriétés.||

</div>

<div class="db-table">

## [prelib\_oeuvreprix](https://crbc-dataset.huma-num.fr/prelib/prelib_oeuvreprix)

*id, annee, oeuvre\_id, prix\_id*

3 rows

</div>

<div class="db-table">

## [prelib\_paraitdans](https://crbc-dataset.huma-num.fr/prelib/prelib_paraitdans)

*id, jour\_parution, mois\_parution, annee\_parution, numero\_revue,
page\_debut, page\_fin, oeuvre\_id, revue\_id*

1,850 rows

</div>

<div class="db-table">

## [prelib\_pays](https://crbc-dataset.huma-num.fr/prelib/prelib_pays)

*id, nom, wikidata, iso3166\_alpha\_2, iso3166\_alpha\_3,
iso3166\_alpha\_4*

36 rows

</div>

<div class="db-table">

## [prelib\_personne](https://crbc-dataset.huma-num.fr/prelib/prelib_personne)

*id, sexe, nom\_usuel, nom\_etat\_civil, prenom\_etat\_civil,
particule\_noblesse, jour\_naissance, mois\_naissance, annee\_naissance,
jour\_deces, mois\_deces, annee\_deces, langue\_maternelle\_1,
langue\_maternelle\_2, langue\_maternelle\_3, wikidata, idref, ark\_bnf,
isni, viaf, aire\_geographique\_deces\_id,
aire\_geographique\_naissance\_id, confession\_religieuse\_id,
departement\_deces\_id, departement\_naissance\_id,
langue\_usuelle\_1\_id, langue\_usuelle\_2\_id, langue\_usuelle\_3\_id,
pays\_deces\_id, pays\_naissance\_id, ville\_deces\_id,
ville\_naissance\_id*

2,365 rows

<div class="alignment">

| Original                             | Alignment | Notes |
| ------------------------------------ | --------- | ----- |
| id                                   |           |       |
| sexe                                 |           |       |
| nom\_usuel                           |           |       |
| nom\_etat\_civil                     |           |       |
| prenom\_etat\_civil                  |           |       |
| particule\_noblesse                  |           |       |
| jour\_naissance                      |           |       |
| mois\_naissance                      |           |       |
| annee\_naissance                     |           |       |
| jour\_deces                          |           |       |
| mois\_deces                          |           |       |
| annee\_deces                         |           |       |
| langue\_maternelle\_1                |           |       |
| langue\_maternelle\_2                |           |       |
| langue\_maternelle\_3                |           |       |
| wikidata, idref                      |           |       |
| ark\_bnf                             |           |       |
| isni                                 |           |       |
| viaf                                 |           |       |
| aire\_geographique\_deces\_id        |           |       |
| aire\_geographique\_naissance\_id    |           |       |
| confession\_religieuse\_id           |           |       |
| departement\_deces\_id               |           |       |
| departement\_naissance\_id           |           |       |
| langue\_usuelle\_1\_id               |           |       |
| langue\_usuelle\_2\_id               |           |       |
| langue\_usuelle\_3\_id               |           |       |
| pays\_deces\_id, pays\_naissance\_id |           |       |
| ville\_deces\_id                     |           |       |
| ville\_naissance\_id                 |           |       |

**crm:E21 Person** 

</div>

</div>

<div class="db-table">

## [prelib\_prix](https://crbc-dataset.huma-num.fr/prelib/prelib_prix)

*id, nom, wikidata*

21 rows

</div>

<div class="db-table">

## [prelib\_prix\_institutions](https://crbc-dataset.huma-num.fr/prelib/prelib_prix_institutions)

*id, prix\_id, collectif\_id*

21 rows

</div>

<div class="db-table">

## [prelib\_profession](https://crbc-dataset.huma-num.fr/prelib/prelib_profession)

*id, intitule, qualite\_id, employeur, date\_debut, date\_fin,
annee\_debut, annee\_fin, ordre, batiment\_id, departement\_id,
pays\_id, personne\_id, ville\_id, aire\_geographique\_id, groupe\_id,
type\_groupe\_id*

2,701 rows

</div>

<div class="db-table">

## [prelib\_qualiteparticipecollectif](https://crbc-dataset.huma-num.fr/prelib/prelib_qualiteparticipecollectif)

*id, nom*

108 rows

</div>

<div class="db-table">

## [prelib\_qualiterelation](https://crbc-dataset.huma-num.fr/prelib/prelib_qualiterelation)

*id, nom, relation\_inverse\_id, wikidata*

53 rows

</div>

<div class="db-table">

## [prelib\_recipiendaireprix](https://crbc-dataset.huma-num.fr/prelib/prelib_recipiendaireprix)

*id, annee, personne\_id, prix\_id*

36 rows

</div>

<div class="db-table">

## [prelib\_relationinterpersonnelle](https://crbc-dataset.huma-num.fr/prelib/prelib_relationinterpersonnelle)

*id, jour\_debut\_relation, mois\_debut\_relation,
annee\_debut\_relation, jour\_fin\_relation, mois\_fin\_relation,
annee\_fin\_relation, personne\_id, qualite\_relation\_id, relation\_id*

1,312 rows

</div>

<div class="db-table">

## [prelib\_revue](https://crbc-dataset.huma-num.fr/prelib/prelib_revue)

*id, titre, titre\_alt\_1, titre\_alt\_2, titre\_alt\_3, titre\_alt\_4,
titre\_alt\_5, sous\_titre\_1, sous\_titre\_2, sous\_titre\_3,
slogan\_1, slogan\_2, slogan\_3, issn, issn\_numerique, wikidata, sudoc,
ark\_bnf, oclc, annee\_debut, annee\_fin*

260 rows

</div>

<div class="db-table">

## [prelib\_sourcepersonne](https://crbc-dataset.huma-num.fr/prelib/prelib_sourcepersonne)

*id, page\_debut, page\_fin, concerne, edition\_id, personne\_id*

8 rows

</div>

<div class="db-table">

## [prelib\_typecollectif](https://crbc-dataset.huma-num.fr/prelib/prelib_typecollectif)

*id, nom*

91 rows

</div>

<div class="db-table">

## [prelib\_typeoeuvre](https://crbc-dataset.huma-num.fr/prelib/prelib_typeoeuvre)

*id, intitule, commentaire*

32 rows

</div>

<div class="db-table">

## [prelib\_typerelationoeuvres](https://crbc-dataset.huma-num.fr/prelib/prelib_typerelationoeuvres)

*id, nom*

5 rows

</div>

<div class="db-table">

## [prelib\_typerelationrevues](https://crbc-dataset.huma-num.fr/prelib/prelib_typerelationrevues)

*id, nom, abbreviation, relation\_inverse\_id*

8 rows

</div>

<div class="db-table">

## [prelib\_ville](https://crbc-dataset.huma-num.fr/prelib/prelib_ville)

*id, nom, wikidata, idref, pays\_id, latitude, longitude*

766 rows

</div>

<div class="db-table">

## [prelib\_airegeographique\_fts](https://crbc-dataset.huma-num.fr/prelib/prelib_airegeographique_fts) *(hidden)*

*nom, wikidata, prelib\_airegeographique\_fts, rank*

39 rows

</div>

<div class="db-table">

## [prelib\_airegeographique\_fts\_config](https://crbc-dataset.huma-num.fr/prelib/prelib_airegeographique_fts_config) *(hidden)*

*k, v*

1 row

</div>

<div class="db-table">

## [prelib\_airegeographique\_fts\_data](https://crbc-dataset.huma-num.fr/prelib/prelib_airegeographique_fts_data) *(hidden)*

*id, block*

3 rows

</div>

<div class="db-table">

## [prelib\_airegeographique\_fts\_docsize](https://crbc-dataset.huma-num.fr/prelib/prelib_airegeographique_fts_docsize) *(hidden)*

*id, sz*

39 rows

</div>

<div class="db-table">

## [prelib\_airegeographique\_fts\_idx](https://crbc-dataset.huma-num.fr/prelib/prelib_airegeographique_fts_idx) *(hidden)*

*segid, term, pgno*

1 row

</div>

<div class="db-table">

## [prelib\_appellationpersonne\_fts](https://crbc-dataset.huma-num.fr/prelib/prelib_appellationpersonne_fts) *(hidden)*

*appellation, prelib\_appellationpersonne\_fts, rank*

3,425 rows

</div>

<div class="db-table">

## [prelib\_appellationpersonne\_fts\_config](https://crbc-dataset.huma-num.fr/prelib/prelib_appellationpersonne_fts_config) *(hidden)*

*k, v*

1 row

</div>

<div class="db-table">

## [prelib\_appellationpersonne\_fts\_data](https://crbc-dataset.huma-num.fr/prelib/prelib_appellationpersonne_fts_data) *(hidden)*

*id, block*

15 rows

</div>

<div class="db-table">

## [prelib\_appellationpersonne\_fts\_docsize](https://crbc-dataset.huma-num.fr/prelib/prelib_appellationpersonne_fts_docsize) *(hidden)*

*id, sz*

3,425 rows

</div>

<div class="db-table">

## [prelib\_appellationpersonne\_fts\_idx](https://crbc-dataset.huma-num.fr/prelib/prelib_appellationpersonne_fts_idx) *(hidden)*

*segid, term, pgno*

13 rows

</div>

<div class="db-table">

## [prelib\_departement\_fts](https://crbc-dataset.huma-num.fr/prelib/prelib_departement_fts) *(hidden)*

*nom, wikidata, prelib\_departement\_fts, rank*

46 rows

</div>

<div class="db-table">

## [prelib\_departement\_fts\_config](https://crbc-dataset.huma-num.fr/prelib/prelib_departement_fts_config) *(hidden)*

*k, v*

1 row

</div>

<div class="db-table">

## [prelib\_departement\_fts\_data](https://crbc-dataset.huma-num.fr/prelib/prelib_departement_fts_data) *(hidden)*

*id, block*

3 rows

</div>

<div class="db-table">

## [prelib\_departement\_fts\_docsize](https://crbc-dataset.huma-num.fr/prelib/prelib_departement_fts_docsize) *(hidden)*

*id, sz*

46 rows

</div>

<div class="db-table">

## [prelib\_departement\_fts\_idx](https://crbc-dataset.huma-num.fr/prelib/prelib_departement_fts_idx) *(hidden)*

*segid, term, pgno*

1 row

</div>

<div class="db-table">

## [prelib\_fonctionecritoeuvre\_fts](https://crbc-dataset.huma-num.fr/prelib/prelib_fonctionecritoeuvre_fts) *(hidden)*

*nom, code\_idref, prelib\_fonctionecritoeuvre\_fts, rank*

19 rows

</div>

<div class="db-table">

## [prelib\_fonctionecritoeuvre\_fts\_config](https://crbc-dataset.huma-num.fr/prelib/prelib_fonctionecritoeuvre_fts_config) *(hidden)*

*k, v*

1 row

</div>

<div class="db-table">

## [prelib\_fonctionecritoeuvre\_fts\_data](https://crbc-dataset.huma-num.fr/prelib/prelib_fonctionecritoeuvre_fts_data) *(hidden)*

*id, block*

3 rows

</div>

<div class="db-table">

## [prelib\_fonctionecritoeuvre\_fts\_docsize](https://crbc-dataset.huma-num.fr/prelib/prelib_fonctionecritoeuvre_fts_docsize) *(hidden)*

*id, sz*

19 rows

</div>

<div class="db-table">

## [prelib\_fonctionecritoeuvre\_fts\_idx](https://crbc-dataset.huma-num.fr/prelib/prelib_fonctionecritoeuvre_fts_idx) *(hidden)*

*segid, term, pgno*

1 row

</div>

<div class="db-table">

## [prelib\_langue\_fts](https://crbc-dataset.huma-num.fr/prelib/prelib_langue_fts) *(hidden)*

*nom, wikidata, code\_iso\_639\_3, prelib\_langue\_fts, rank*

31 rows

</div>

<div class="db-table">

## [prelib\_langue\_fts\_config](https://crbc-dataset.huma-num.fr/prelib/prelib_langue_fts_config) *(hidden)*

*k, v*

1 row

</div>

<div class="db-table">

## [prelib\_langue\_fts\_data](https://crbc-dataset.huma-num.fr/prelib/prelib_langue_fts_data) *(hidden)*

*id, block*

3 rows

</div>

<div class="db-table">

## [prelib\_langue\_fts\_docsize](https://crbc-dataset.huma-num.fr/prelib/prelib_langue_fts_docsize) *(hidden)*

*id, sz*

28 rows

</div>

<div class="db-table">

## [prelib\_langue\_fts\_idx](https://crbc-dataset.huma-num.fr/prelib/prelib_langue_fts_idx) *(hidden)*

*segid, term, pgno*

1 row

</div>

<div class="db-table">

## [prelib\_pays\_fts](https://crbc-dataset.huma-num.fr/prelib/prelib_pays_fts) *(hidden)*

*nom, prelib\_pays\_fts, rank*

36 rows

</div>

<div class="db-table">

## [prelib\_pays\_fts\_config](https://crbc-dataset.huma-num.fr/prelib/prelib_pays_fts_config) *(hidden)*

*k, v*

1 row

</div>

<div class="db-table">

## [prelib\_pays\_fts\_data](https://crbc-dataset.huma-num.fr/prelib/prelib_pays_fts_data) *(hidden)*

*id, block*

3 rows

</div>

<div class="db-table">

## [prelib\_pays\_fts\_docsize](https://crbc-dataset.huma-num.fr/prelib/prelib_pays_fts_docsize) *(hidden)*

*id, sz*

36 rows

</div>

<div class="db-table">

## [prelib\_pays\_fts\_idx](https://crbc-dataset.huma-num.fr/prelib/prelib_pays_fts_idx) *(hidden)*

*segid, term, pgno*

1 row

</div>

<div class="db-table">

## [prelib\_personne\_fts](https://crbc-dataset.huma-num.fr/prelib/prelib_personne_fts) *(hidden)*

*nom\_usuel, prelib\_personne\_fts, rank*

2,365 rows

</div>

<div class="db-table">

## [prelib\_personne\_fts\_config](https://crbc-dataset.huma-num.fr/prelib/prelib_personne_fts_config) *(hidden)*

*k, v*

1 row

</div>

<div class="db-table">

## [prelib\_personne\_fts\_data](https://crbc-dataset.huma-num.fr/prelib/prelib_personne_fts_data) *(hidden)*

*id, block*

12 rows

</div>

<div class="db-table">

## [prelib\_personne\_fts\_docsize](https://crbc-dataset.huma-num.fr/prelib/prelib_personne_fts_docsize) *(hidden)*

*id, sz*

2,365 rows

</div>

<div class="db-table">

## [prelib\_personne\_fts\_idx](https://crbc-dataset.huma-num.fr/prelib/prelib_personne_fts_idx) *(hidden)*

*segid, term, pgno*

10 rows

</div>

<div class="db-table">

## [prelib\_revue\_fts](https://crbc-dataset.huma-num.fr/prelib/prelib_revue_fts) *(hidden)*

*titre, titre\_alt\_1, titre\_alt\_2, titre\_alt\_3, titre\_alt\_4,
titre\_alt\_5, sous\_titre\_1, sous\_titre\_2, sous\_titre\_3,
slogan\_1, slogan\_2, slogan\_3, prelib\_revue\_fts, rank*

260 rows

</div>

<div class="db-table">

## [prelib\_revue\_fts\_config](https://crbc-dataset.huma-num.fr/prelib/prelib_revue_fts_config) *(hidden)*

*k, v*

1 row

</div>

<div class="db-table">

## [prelib\_revue\_fts\_data](https://crbc-dataset.huma-num.fr/prelib/prelib_revue_fts_data) *(hidden)*

*id, block*

4 rows

</div>

<div class="db-table">

## [prelib\_revue\_fts\_docsize](https://crbc-dataset.huma-num.fr/prelib/prelib_revue_fts_docsize) *(hidden)*

*id, sz*

260 rows

</div>

<div class="db-table">

## [prelib\_revue\_fts\_idx](https://crbc-dataset.huma-num.fr/prelib/prelib_revue_fts_idx) *(hidden)*

*segid, term, pgno*

2 rows

</div>

<div class="db-table">

## [prelib\_ville\_fts](https://crbc-dataset.huma-num.fr/prelib/prelib_ville_fts) *(hidden)*

*nom, wikidata, idref, prelib\_ville\_fts, rank*

766 rows

</div>

<div class="db-table">

## [prelib\_ville\_fts\_config](https://crbc-dataset.huma-num.fr/prelib/prelib_ville_fts_config) *(hidden)*

*k, v*

1 row

</div>

<div class="db-table">

## [prelib\_ville\_fts\_data](https://crbc-dataset.huma-num.fr/prelib/prelib_ville_fts_data) *(hidden)*

*id, block*

7 rows

</div>

<div class="db-table">

## [prelib\_ville\_fts\_docsize](https://crbc-dataset.huma-num.fr/prelib/prelib_ville_fts_docsize) *(hidden)*

*id, sz*

742 rows

</div>

<div class="db-table">

## [prelib\_ville\_fts\_idx](https://crbc-dataset.huma-num.fr/prelib/prelib_ville_fts_idx) *(hidden)*

*segid, term, pgno*

5 rows

</div>

</div>

Powered by [Datasette](https://datasette.io/ "Datasette v0.57.1")· Query
took 99.364ms · Data license: [Licence Ouverte
version 2.0](https://www.etalab.gouv.fr/wp-content/uploads/2017/04/ETALAB-Licence-Ouverte-v2.0.pdf)
