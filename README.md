# NmG Oefenen

Een kleine web-app om NmG-gebaren te oefenen met je eigen woordenlijsten. Hij werkt op iPhone en iPad.

- Je maakt zoveel lijsten als je wilt en oefent met één of meer lijsten tegelijk.
- De woorden komen in willekeurige volgorde. Weet je een woord niet, dan komt het een paar kaarten later terug.
- Per woord houdt de app bij hoe vaak je het goed en fout had. Een woord staat op *Ken ik* als je het 3 keer achter elkaar wist.
- Alles blijft op je eigen apparaat. Er gaat niets naar een server. Met "Back-up maken" bewaar je je lijsten als bestand, bijvoorbeeld in je cloudopslag.

## Bestanden

- `index.html`: de hele app (opmaak en code).
- `sw.js`: zorgt dat de app ook zonder internet werkt.
- `manifest.webmanifest` en `icons/`: naam en icoon op het beginscherm.

## Online

De app staat op **https://nmg.bamaloe.nl**, via Cloudflare Pages. Cloudflare is gekoppeld aan deze repository: na elke push naar `main` staat de nieuwe versie binnen een minuut online.

Alleen de app-bestanden komen online (`index.html`, `sw.js`, `manifest.webmanifest`, `icons/`). Dat staat in het build command in Cloudflare (Settings > Build). Komt er een bestand bij dat de app nodig heeft, zet het daar dan ook in.

Het domein bamaloe.nl staat bij mijn.host. Daar wijst het record `CNAME nmg` naar `nmg-oefenen.pages.dev`.

## Op de iPad of iPhone zetten

1. Open het adres in **Safari**.
2. Tik op het deel-icoon en kies **Zet op beginscherm**.
3. Gebruik de app voortaan via het icoon. Let op: de app op het beginscherm en dezelfde pagina in Safari hebben elk hun eigen opslag.

## Nieuwe versie

Pas de bestanden aan, commit en push. De app haalt bij de volgende start met internet zelf de nieuwe versie op. Je lijsten blijven gewoon staan.
