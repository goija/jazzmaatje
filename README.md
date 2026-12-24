# Jazzmaatje

De cockpit bundelt meerdere zelfstandige, offline-first toepassingen in één browseromgeving (met zijbalkmodules, hoofd-tabs en export-/auditfuncties), zonder externe cloud- of Python-afhankelijkheden.

### Zijbalk-toepassingen (bediening, transport & kluis)

* **Web Serial & NMEA-Simulator:** Leest NMEA-0183-stromen uit (bijv. een VK-162 GPS op 9600 baud) met chunk-buffering, XOR-controle, Ubuntu-fix-kopie en een 1 Hz simulator met automatische fallback.


* **Zero-Python WebRTC P2P:** Zet serverless `RTCPeerConnection`-koppelingen op (`iceServers: []`) met datakanalen voor `nmea`, `geodesie`, `solid-pod` en `bestand` (inclusief 16 KB-chunks en SHA-256-verificatie).


* **W3C Solid POD Vault & Exports:** Beheert snapshots in RAM (en optioneel LDP `PUT`/`GET`), genereert RDF/Turtle (`.ttl`) en `.acl`, berekent SHA-256-hashes en exporteert `.gpx`, `.nmea`, `.geojson`, `.aprs` en `.md`.


* **Web Audio Sonificatie & W3C API's:** Koppelt GPS/navigatie aan geluid (Wuxing-akkoorden, XTE-stereobaken, 1 Hz PPS-puls) en ontsluit browser-API's zoals Geolocation, Wake Lock, SpeechSynthesis en vibratie.



### Hoofd-tabs (analyse, navigatie & rekenmodules)

1. **GPS Cockpit:** Visualiseert satellieten (`$GPGSV`/`$GPGSA`), SNR-balken, kompas met XTE-CDI en Jean Meeus zon-/maanstanden naast DOP- en Garmin-foutmaten (`$PGRME`).


2. **Track & Ankerwacht:** Tekent spoor, waypoints en AIS-doelen (`!AIVDM`), houdt afstand/snelheid bij, bewaakt een ankerstraal met alarm en toont OpenCPN-marinewaarden (`$SDDBT`, `$WIMWV`, `$YXMTW`).


3. **Radio & NTP:** Berekent Maidenhead QTH, stelt APRS-frames samen en synchroniseert 15-seconden FT8-slots met klokdrift uit `$GPZDA`.


4. **Geodesie & Planimeter:** Rekent tussen WGS84, RD New (`EPSG:28992`), UTM en ECEF, berekent grootcirkel/loxodroom, reduceert theodolietmetingen en meet oppervlaktes via klikpunten.


5. **60 JiaZi & Möbius:** Berekent de vier pilaren, Wuxing-relaties, Maya Tzolk'in/maancycli en een visualisatie van 60/120-staps Möbiusbanden.


6. **LAN & Wireshark:** Bouwt displayfilters (o.a. `stun || turnchannel`, mDNS, Cast, `gpsd`), controleert WebRTC-ICE op externe lekken en ontleedt netwerkscans naar CSV/JSON/Markdown/POD.


7. **NMEA Inspector & Gids:** Filtert OpenCPN-zinnen, genereert autopilot-uitvoer (`$ECAPB`/`$ECRMB`/`$ECXTE`), converteert `ddmm.mmmm` naar DD/DMS en doorzoekt een naslagwerk van NMEA/Garmin-codes.


8. **Getaltheorie & While:** Ontbindt getallen (standaard `6179`), berekent $\mu(n)$, $\Lambda(n)$ en $\phi(n)$, draait Kaprekar `6174` met repdigit/cyclus-guard, SPF-zeef + Riemann $R(x)$ en Dijkstra.


9. **ELS Decider (BlooP/FlooP):** Zoekt syntactische equidistant letter sequences in genormaliseerde tekst met matrix-overlay, een begrensde `FlooP`/MU-LOOP-simulator en RDF/Turtle- + Markdown-export (plus nulmodel-vergelijking in de uitgebouwde variant).


10. **Turing Decider & Tests:** Simuleert stap-voor-stap Turingmachines op een tape (`even_bin`, palindroom, begrensde Kaprekar-check en `MU-LOOP`-guard), vergelijkt rekenklassen en draait ingesloten unit-tests.


11. **Audio/MIDI-Controller Brug (uitbreiding):** Verbindt een ruwe audio-ingang (`getUserMedia` zonder spraakfilters) met `GainNode`/`BiquadFilterNode`, Web MIDI (`CC`) en seriële controllercommando's (`GAIN`, `FILTER`, `CC`).

### Aangrenzende documentatie- en archiefcontext

* **Jazzmaatje (`jazzmaatje_documentatie_rdf_beschrijving.md`):** Legt een RDF/Turtle- en Markdown-beschrijving vast voor de jazz-muziek-/archiefstudio (met expliciete vermelding dat live-inhoud op de remote URL niet via zoekresultaten is geverifieerd en met dezelfde persoonlijke gebruiksvoorwaarden).



Welke van deze toepassingen wil je als eerste in detail nalopen of testen met eigen data?

## Terminatie & Guards (BlooP / FlooP-parallel)
De Kaprekar- en iteratielussen combineren een harde staplimiet (`maxIter`, analoog aan de *bounded loop*-gedachte uit BlooP) met domeinspecifieke guard-checks (repdigits zoals `1111` en herhaalde toestanden in `seen`). Zo blijft de UI responsief bij onbegrensde zoeklussen (*FlooP / μ-zoeken*) zonder te doen alsof een runtime-limiet het stopprobleem oplost.

# G-Mouse Geodesie, Radio/NTP, 60 JiaZi, LAN/Wireshark Audit & W3C Solid POD Cockpit

Offline-first, single-file HTML5/CSS3/ES6+ cockpit (**Zero-Python**, zonder externe frameworks of webfonts) voor GNSS/NMEA-0183-telemetrie, geodetische conversies, radio- en NTP-synchronisatie, 60 JiaZi-tijdcycli, LAN/Wireshark-auditing, W3C Solid POD-snapshots en getaltheoretische verificaties.

## Kernarchitectuur
- **Zero-cloud & client-side**: draait volledig in de browser met directe DOM-manipulatie, `localStorage`-vrije RAM-staat en optionele lokale W3C Solid POD-koppeling (`HTTP PUT`/`GET`, `.ttl` en `.acl`).
- **Toegankelijkheid (WCAG 2.2 AAA-gericht)**: 4 ingebouwde thema's (*Nocturne*, *Meekrab*, *Kiln / Archief Tholen*, *Bauhaus*), instelbare tekstgrootte (`A-`/`A+`), inklapbare zijbalk en optionele Web Speech-narration.
- **Integriteit**: SHA-256-verificatie met Web Crypto (`crypto.subtle`) en een pure-JS fallback (`sha256Pure`).

## Zijbalkmodules (4 tabs)
1. **Serial**: Web Serial API-client (standaard 9600 baud voor o.a. VK-162), veilige disconnect, auto-fallback naar een 1 Hz NMEA-simulator, Ubuntu-commandohulp (`/dev/ttyACM0`), chunk-split buffer test en handmatige NMEA/OpenCPN-injectie.
2. **WebRTC**: serverless P2P (`iceServers: []`) met 1-klik `BroadcastChannel`-koppeling of handmatige SDP-uitwisseling over vier datakanalen (`nmea`, `geodesie`, `solid-pod`, `bestand`) inclusief 16 KB-bestandsoverdracht en SHA-256-controle.
3. **Solid**: RAM-kluis voor RDF/Turtle-snapshots (`.ttl`), `.acl`-autorisaties en exports naar `.ttl`, `.acl`, `.gpx`, `.nmea`, `.geojson` en `.aprs`.
4. **Audio & W3C APIs**: Web Audio-sonificatie (Wuxing-akkoord, XTE-stereobaken, 1 Hz fix-puls, oscilloscoop) plus status en bediening voor Geolocation, Wake Lock, SpeechSynthesis en Vibration.

## Hoofdcockpit (8 tabs + live telemetriestrip)
1. **GPS Cockpit**: GNSS-skyplot (`$GPGSV`/`$GPGSA`), SNR-grafiek, kompas met XTE-CDI en referentieassen, DOP/Garmin-EPE en live Jean Meeus Zon/Maan-ephemeriden.
2. **Track & Ankerwacht**: trackplotter met waypoints, boordcomputer, instelbare ankerwacht met alarm, OpenCPN-instrumenten en 6-bit AIS-decoder (`!AIVDM`/`!AIVDO`).
3. **Radio & NTP**: Maidenhead-locator, APRS-framegenerator, FT8/WSJT-X 15s-slotweergave en klokdriftgrafiek op basis van `$GPZDA`.
4. **Geodesie & Planimeter**: WGS84 ↔ RD New (`EPSG:28992`), UTM, ECEF, grootcirkel/loxodroom, theodolietreductie en interactieve polaire planimeter.
5. **60 JiaZi & Möbius**: berekening van Jaar-, Maand-, Dag- en ShiChen-pilaren (60/120-cyclus), Wuxing-relaties, Maya Tzolk'in/maancycli en visualisatie.
6. **LAN & Wireshark**: dynamische Wireshark-displayfilters, WebRTC ICE/DTLS/SCTP-audit (`zero-cloud`-check) en offline logparser met OUI-herkenning en export naar CSV, JSON, Markdown of Solid POD.
7. **NMEA Inspector & Gids**: OpenCPN-multiplexerfilter, autopilot-uitvoer (`$ECAPB`/`$ECRMB`/`$ECXTE`), `ddmm.mmmm ↔ DD/DMS`-converter, live decodertabel, zoekbare code-referentie en pauzeerbare raw terminal.
8. **Getaltheorie & While**: priemfactorisatie en rekenkundige functies (`μ`, `Λ`, `ϕ`, standaard op `n = 6179`), Kaprekar-routine (`6174`) met repdigit/cyclus-guard, SPF-zeef + Ramanujan–Soldner `li(y)` / Riemann `R(x)` en Dijkstra-kortstepad.

## Gebruik & beperkingen
- Open het HTML-bestand lokaal of via een statische server in een moderne browser met ondersteuning voor de gewenste API's (Web Serial vereist doorgaans een ondersteunde Chromium-browser en lokale rechten op de seriële poort).
- In de footer van de applicatie is vastgelegd dat het gebruik is bedoeld voor particulieren en niet voor bedrijven of overheden.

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
