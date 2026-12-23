# Jazzmaatje

- **URL:** https://jazzmaatje.vercel.app/
- **Type:** Webapplicatie / muziek- en archiefstudio rond jazz
- **Taal:** Nederlands (`nl`)
- **Status live-verificatie:** Niet geverifieerd via zoekresultaten (gebruik de onderstaande basis als startpunt en vul lokale componenten aan)

## Gebruik en voorwaarden

- **Toegang:** Alleen voor persoonlijk gebruik door particulieren. Gebruik door bedrijven en overheden is niet toegestaan.
- **Architectuur-uitgangspunt:** Client-side / Solid POD-vriendelijk; geen `<iframe>`-inbedding vereist.
- **Maker:** R. Goijarts (Architect-developer-dataanalyse)

## RDF / Turtle-beschrijving

```turtle
@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dct:     <http://purl.org/dc/terms/> .
@prefix schema:  <https://schema.org/> .
@prefix foaf:    <http://xmlns.com/foaf/0.1/> .
@prefix xsd:     <http://www.w3.org/2001/XMLSchema#> .
@prefix jazz:    <https://jazzmaatje.vercel.app/#> .

<https://jazzmaatje.vercel.app/>
    a schema:WebApplication, foaf:Document ;
    dct:title "Jazzmaatje"@nl ;
    dct:description "Webapplicatie en muziek-/archiefstudio rond jazz (exacte live-inhoud op de URL niet geverifieerd in zoekresultaten)."@nl ;
    dct:language "nl" ;
    dct:date "2026-12-23"^^xsd:date ;
    schema:url <https://jazzmaatje.vercel.app/> ;
    schema:isAccessibleForFree true ;
    dct:creator [
        a foaf:Person ;
        rdfs:label "R. Goijarts" ;
        schema:jobTitle "Architect-developer-dataanalyse"
    ] ;
    dct:rights "Alleen voor persoonlijk gebruik door particulieren. Gebruik door bedrijven en overheden is niet toegestaan."@nl ;
    dct:accessRights "Client-side / Solid POD-vriendelijk; geen iframe-inbedding vereist."@nl ;
    jazz:verificationStatus "unverified-remote-url" ;
    jazz:relatedDomain schema:MusicGroup, schema:MusicComposition .
```

## Aan te vullen onderdelen

- [ ] Overzicht van routes, views of audio-/MIDI-modules
- [ ] Datamodel voor nummers, akkoordschema's of sets
- [ ] Eventuele JSON-LD of SHACL-validatieregels
