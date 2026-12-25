# NmG Oefenen: projectgids voor Claude

Een kleine web-app (PWA) om NmG-gebaren (Nederlands met Gebaren) te oefenen met eigen woordenlijsten. Gemaakt door Barry voor zijn vrouw, die een NmG-cursus volgt. Ze gebruikt hem dagelijks op haar iPad via een snelkoppeling op het beginscherm. Misschien deelt ze hem later met medecursisten.

Alles blijft op het apparaat (localStorage). Er is geen server en geen account. Bezoeken worden alleen anoniem geteld met Cloudflare Web Analytics (zonder cookies); Cloudflare Pages voegt dat script bij elke deploy zelf toe, het staat niet in de code. Zie de privacyverklaring op www.bamaloe.nl/privacy/. De interface en alle teksten zijn in het Nederlands.

## Afspraken met Barry

- **Eerst uitdenken, dan bouwen.** Bij een nieuw idee eerst een voorstel of schets in de chat. Pas bouwen na "bouwen maar" of een duidelijk ja.
- **Nooit testen op de iPad van zijn vrouw** of met haar gegevens. Testen gebeurt lokaal in de browser met testdata.
- **Barry pusht zelf** via GitHub Desktop. Claude commit (met de gebruikelijke Co-Authored-By-regel) maar pusht niet.
- Wachtwoorden, codes en toestemmingsschermen (GitHub, Cloudflare) doet Barry zelf.
- Teksten voor gebruikers: gewone taal, warm en kort, geen jargon, geen em-dashes. Noem geen specifieke cloudopslag (zij gebruikt Google Drive); zeg "een veilige plek buiten dit apparaat, bijvoorbeeld in je cloudopslag".
- Geen externe bibliotheken of CDN's. De app is bewust één bestand dat volledig offline werkt.

## Bestanden

- `index.html`: de hele app (CSS + vanilla JS in één IIFE). Ongeveer 1800 regels.
- `sw.js`: service worker, network-first met `no-cache`, zodat een push direct doorkomt. Bevat de constante `CACHE`.
- `manifest.webmanifest`, `icons/`: naam en icoon voor het beginscherm.
- `README.md`: uitleg voor Barry (publiceren, op de iPad zetten).
- `demo/` (staat in `.gitignore`, alleen lokaal): `opname.mjs` is een Playwright-script dat een demovideo opneemt en tegelijk dient als **regressietest** door de hele app.

Online op **https://nmg.bamaloe.nl** via Cloudflare Pages (repo `Barry-Westdorp/nmg-oefenen`, branch `main`). Zie "Hosting".

## Werkwijze bij elke wijziging

1. Pas `index.html` aan.
2. Zet `BIJGEWERKT` (bovenin het script) op de datum van vandaag. Die staat onder Instellingen als "App bijgewerkt op ...", zo kan zijn vrouw zien of ze de nieuwe versie heeft.
3. Verhoog `CACHE` in `sw.js` (`nmg-oefenen-vNN`).
4. Syntaxcontrole van het script:
   ```bash
   node -e 'const s=require("fs").readFileSync("index.html","utf8");const m=s.match(/<script>([\s\S]*)<\/script>/);new Function(m[1]);console.log("ok")'
   ```
5. Testen in de ingebouwde browser via een lokale server (`python3 -m http.server 8765 --bind 127.0.0.1` in deze map, op de achtergrond), op tabletformaat (768x1024) en mobiel (375x812). Testdata zet je via `localStorage` in de pagina; tikken en slepen kun je nabootsen met `PointerEvent`s.
6. Bij grotere wijzigingen het demodraaiboek draaien (duurt ongeveer 2,5 minuut, exit 0 = goed):
   ```bash
   cd demo && node opname.mjs
   ```
   Downloads in tests onderscheppen (bijv. `HTMLAnchorElement.prototype.click` stubben), zodat er geen bestanden op de Mac van Barry belanden.
7. Committen; Barry pusht. Na de push kun je de live versie controleren door `BIJGEWERKT` en `CACHE` op `https://nmg.bamaloe.nl` op te halen.

## Testmodus voor datums

- `#test-7` achter het adres: de app doet alsof het 7 december is.
- `#test-4-27`: maand-dag, bijvoorbeeld Koningsdag.
- `window.__nmgTestDatum` (timestamp) kan ook, dat gebruikt het demoscript.

Alles wat met "vandaag" rekent, gebruikt `nu()`. Gebruik nooit `Date.now()` of `new Date()` voor iets wat de gebruiker als datum ziet, anders werkt de testmodus niet. Dagen tellen in **kalenderdagen** (`daysSince` via `middag()`), niet in blokken van 24 uur.

## Opslag (localStorage)

| Sleutel | Inhoud |
|---|---|
| `nmg-oefenen-v1` | lijsten met woorden (de kern) |
| `nmg-oefenen-groepen` | eigen groepen van lijsten |
| `nmg-oefenen-dagen` | aantal geoefende kaarten per dag (voor de reeks), ouder dan 400 dagen wordt opgeruimd |
| `nmg-oefenen-record` | `{best}`: langste reeks ooit, wordt nooit kleiner |
| `nmg-oefenen-instellingen` | `SET`: opfristermijn, verjaardag, back-upherinnering, opbergen, controle, kleuren |
| `nmg-oefenen-advent` | geopende luikjes per jaar |
| `nmg-oefenen-herstelpunten` | automatische kopieën (max. 10) |
| `nmg-oefenen-laatste-backup` | tijdstip laatste back-upbestand |
| `nmg-oefenen-backup-pip` | wanneer Pip om een back-up vroeg, "Later", aantal tips |
| `nmg-oefenen-uitgepakt` | dag waarop ze haar laatste nieuwe woord kende (strik op Pips hoofd), niet in de back-up |
| `nmg-oefenen-koppel` | woord waarvoor een gebaarlink wordt gezocht (30 min geldig) |
| `nmg-oefenen-opbergen` | `{gevraagd, gecontroleerd}`: dag van Pips laatste opbergvoorstel en laatste controle, niet in de back-up |

Gegevens horen bij het webadres. **Een nieuw adres betekent een lege app**: gebruikers moeten dan een back-up maken en terugzetten. Zie "Hosting" hieronder.

## Opbouw van `index.html`

Secties zijn gemarkeerd met `/* ---------- naam ---------- */`:

- **Constanten en model** (bovenin): `normList`, `normWord` (`goed`, `fout`, `reeks`, `laatst`, `links`, `mijn`, `t` = tijdstip van toevoegen), `normGroep`. Oudere woorden zonder `t`: `toegevoegd(w)` haalt het tijdstip uit het begin van de id (`mkId()` = base36-timestamp + willekeur).
- **Status van een woord** (`status(w)`): opgeborgen (`w.op`, gaat voor alles), nieuw (nooit geoefend), lastig (laatste keer fout), bijna (1-2 keer achter elkaar goed), gekend (3 keer), opfrissen (gekend maar `SET.herhaal` dagen niet geoefend).
- **Opslag**: `LEZERS` + `ververs()`, zie "Meerdere vensters".
- **Back-up en herstelpunten**: `snapshot()`, `makeBackup()` (deelblad op iPad, anders download; geeft true/false terug), `zetTerug`, `maakHerstelpunt` (voor elke grote wijziging), `dagelijksHerstelpunt`.
- **Weergave**: `render()` vervangt steeds de hele `#app` (innerHTML) en houdt invoervelden en focus vast. `view()` kiest het scherm op basis van `S.view`.
- **Pip**: `pipSvg(m, doos)`, `feestdag()`, `pipInfo()`, `pipRonde()`, `pipCard()`.
- **Acties**: één click-handler op `#app` met `data-a="..."`, plus submit-, change- en input-handlers.
- **Slepen**: lijst of groep 1 seconde vasthouden (`HOUD_MS`), daarna verslepen.

## Oefenen

- **Opbergen**: een woord met `w.op` (tijdstip) doet niet mee bij het oefenen: niet in `pipRonde`, `pool()` of de gewone tegels. `w.nv`: tot dan stelt Pip opbergen niet voor. Opbergen en terugzetten gaan via `zetOpgeborgen()` en gelden voor alle exemplaren van het woord. `klaar(c)` = gekend + opgeborgen, voor "alles groen".
  - Pip stelt het voor op het eindscherm (`opbergVoorstel`, `q.opb`): woorden uit de ronde met `reeks >= SET.opberg` (10/20/30 keer goed, 0 = nooit), hooguit 20, één keer per dag, alles aangevinkt. Uitgevinkt = 30 dagen niet vragen. Back-upvraag, record en mijlpaal gaan voor; de felicitatie voor 100 kaarten staat erboven.
  - Met de hand: knop "Woorden opbergen" in een lijst (`S.kiesDoel = 'op'`; "Verplaatsen of kopiëren" is een aparte kiesmodus) of Opbergen in het wijzigpaneel.
  - Tegel "Opgeborgen" (alleen als er zijn) opent het overzicht (`opgeborgenHtml`) met "Weer laten meedoen" en "Controleer er 10".
  - De tegel "Ken ik" telt opgeborgen woorden mee (`klaar(c)`); het Ken ik-overzicht noemt hoeveel er zijn opgeborgen en toont en oefent alleen de woorden die nog meedoen.
  - Controle (`controleWoorden`, `SET.controle` 30/90/0 dagen): Pip zet een regel onder de knoppen. Een controleronde (`q.controle`) kiest de opgeborgen woorden die het langst wachten; een woord dat ze niet weet, doet weer mee (`answer` zet `op` op 0).
- **Pips ronde** (`pipRonde`): maximaal 20 woorden uit de actieve lijsten, op volgorde van belang: opfrissen, lastig, bijna, nieuw. "Ken ik" doet niet mee. Kent ze alles, dan 10 willekeurige als herhaling.
- **Zelf kiezen** (`viewSetup` + `pool()`): lijsten (ook per groep), filter (alles, nog niet gekend, lastig, nieuw, laatst toegevoegd) en een aantal, met een eigen invulvak. Het eigen aantal werkt de teller bij zonder `render()`, anders sluit het toetsenbord en mist de tik op Start. Bij een aantal kiest Start eerst de woorden die het langst wachten (`langstGewacht`: nooit geoefend, dan oudste oefendag, binnen een dag willekeurig), zodat een woord niet in elke ronde van dezelfde dag terugkomt. "Laatst toegevoegd" houdt zijn eigen volgorde.
- **Tegels op het beginscherm** zijn klikbaar en tonen de woorden per status, met "Oefen deze N".
- **Zelfde woord in meer lijsten** (`woordSleutel`: zonder hoofdletters en dubbele spaties): komt maar één keer per ronde (`uniek()`, in `pool`, `pipRonde`, tegels en `startQuiz`), en een antwoord telt voor alle exemplaren (`zelfdeWoorden()` in `answer`). Bij toevoegen meldt `addWords` (via `elders`) dat het woord ook in een andere lijst staat; het wordt wel toegevoegd.
- Tijdens de ronde wordt alles gehusseld. Een woord dat ze niet weet, komt 2-4 kaarten later terug.
- **Reeks**: een dag telt mee na `DAG_MIN` (5) kaarten. Eén gemiste dag per `RUST_PER` (14) dagen is een **rustdag** en breekt de reeks niet (`reeksTot`); hij telt mee in het aantal en staat als maantje in het weekbalkje.
- **Mijlpalen** (`MIJLPALEN`: 3, 7, 14, 21, 30, 50, 75, 100, 150, 200, 365 dagen): Pip viert ze op het eindscherm. Na een rustdag springt de teller 2 omhoog; `q.mijlpaal` vangt een mijlpaal die daarbij wordt overgeslagen ("Je bent de 14 dagen voorbij"). **Kaarten per dag**: elke 100 kaarten op een dag viert Pip op het eindscherm (`q.kaarten`, na record en mijlpaal); vanaf 100 kaarten zegt Pip op het beginscherm om het uur "Al N kaarten vandaag" (nieuwe woorden gaan voor). Medailles en een prijzenkast zijn geprobeerd en bewust weer weggehaald (te veel); niet opnieuw voorstellen zonder dat Barry erom vraagt.
- **Na een onderbreking**: Pip moedigt op het beginscherm aan om een nieuwe reeks te beginnen (het record blijft staan), en viert op het eindscherm als ze een oud record verbreekt (`q.recordWeer`, via `bestVoor` uit `streak()`). Een nieuw record gaat voor de back-upvraag.

## Pip

Het figuurtje (SVG) op het beginscherm en het eindscherm. Stemmingen: super, blij, nieuw, twijfel, mist.
- **3D-look** zonder bibliotheek of filters: alleen verlopen (`PIP_DEFS`, ids `p3-*`, in elke Pip-tekening opgenomen) en helpers `zacht()` (zachte schaduw), `glimp()` (glans), `relief()` (lijn met schaduwrand), `bolOog()`. Licht komt van linksboven. Nieuwe versieringen ook zo tekenen, met een schaduw op het hoofd (`HOED_SCHADUW`).
- **Versieringen door het jaar** (`feestdag()`, voorrang in deze volgorde): verjaardag (eigen datum) > Pasen > Koningsdag (1 dag, 26 april als 27 april op zondag valt) > Dag van de Gebarentalen (23 sept: vlaggenlijn en dovenapplaus) > zomer (juli/aug, zonnebril op het hoofd, bewust) > pietenmuts (15 nov-5 dec) > kerstmuts (6-26 dec) > feesthoedje (27 dec-1 jan). Groeten (`feestTekst` in `pipInfo`): pakjesavond (5 dec), kerstavond, eerste en tweede kerstdag, oudejaarsavond, nieuwjaar; de verjaardag gaat voor, behalve op 31 dec en 1 jan. Staan er nieuwe woorden klaar, dan noemt Pip die achter de groet, met het cadeautje.
- **Adventskalender** in december, met een eigen lijst "Winter en feestdagen".
- **Nieuwe woorden**: woorden die de afgelopen 7 dagen zijn toegevoegd, krijgen een eigen knop. Pip pakt ze samen met haar uit (`info.doos`, doorgegeven als `pipSvg(m, doos)`): `'cadeau'` dicht groen cadeautje (nog nooit geoefende nieuwe woorden), `'open'` open doosje (nieuwe woorden nog niet allemaal "Ken ik", met "Nog N te gaan"), `'strik'` gouden strik op het hoofd, alleen op de uitpakdag: `answer()` zet `UITGEPAKT` op vandaag als het laatste nieuwe woord net gekend werd (`nogUitpakken()`); niet als Pip al een muts of hoedje draagt. `doos === true` is het back-updoosje. Andere stemmingen (mist, twijfel) en feestdagteksten gaan voor.
- **Back-upherinnering** (`backupVraag()`), alleen op het eindscherm na een ronde, en alleen als er sinds de vorige back-up iets is veranderd. Pip vraagt het als:
  - er nog nooit een back-up is gemaakt en er minstens 20 woorden zijn;
  - de laatste back-up `SET.backup` dagen oud is;
  - of er 25 of meer nieuwe woorden zijn bijgekomen.

  Pip vraagt het hooguit één keer per dag, "Later" geeft 3 dagen rust, en de reeks gaat voor. Pip houdt dan een doosje vast.
- Toon: bemoedigend en persoonlijk ("Zullen we...?"), nooit verwijtend.

## Meerdere vensters (belangrijk)

De snelkoppeling op de iPad en Safari kunnen tegelijk open staan. Elke opslagsleutel heeft een lezer in `LEZERS`. `ververs()` vergelijkt de ruwe localStorage-tekst met wat dit venster het laatst zag (`gezien[]`) en leest opnieuw in als die is veranderd.
- Roep `ververs()` aan bovenin elke handler die iets wijzigt, vóór het muteren.
- Elke save-functie zet `gezien[key]`.
- `DAGEN` wordt samengevoegd (per dag het hoogste getal), anders verdwijnt een geoefende dag. Zo is ooit haar reeks weggevallen.

Nieuwe opslagsleutel? Voeg een lezer toe aan `LEZERS`, laat de save-functie `gezien` bijwerken, en neem hem op in `snapshot()`/`zetTerug` als hij in de back-up hoort.

## Uiterlijk en gevoel

- CSS-variabelen bovenin (`--accent` paars `#4A3ECF`, `--hand` oranje, `--good`, `--fris`, `--bijna` blauw, enz.; de statuskleuren moeten duidelijk van elkaar verschillen), met een eigen set voor donkere modus. Lettertypes: `--f-display` (rond), `--f-body` (systeem). Nieuwe stijlen onderaan toevoegen en bestaande kleuren hergebruiken.
- **Statuskleuren kiest ze zelf** (Instellingen > Kleuren, `kleurenHtml`, een `<details>` die standaard dicht is; open/dicht staat in `S.kleurenOpen`): `KLEUREN` (15 kleuren, elk met licht/donker en een zachte en tekstvariant), `SET.kleuren` (alleen afwijkingen van `STANDAARD_KLEUR`, gaat mee in de back-up). `pasKleurenToe()` zet `--st-<stand>`, `--st-<stand>-soft` en `--st-<stand>-ink`; gebruik die voor alles wat een stand aanduidt (bolletjes, labels, balken, kaartranden), niet `--good`/`--fris`. Dezelfde kleur voor twee standen mag. Teksten die een kleur noemen ("Alles groen", "wordt oranje") gebruiken `kleurNaam(k)` of `kn(k)`. Een kleur kiezen werkt alleen vinkjes en namen bij (`kleurenBijwerken`), geen `render()`. Weet ik/Weet ik niet blijven bewust groen en rood. Elk overzicht heeft een knop "Kleur aanpassen" (`kleur-ga`).
- Knoppen: `.btn` (`.primary`, `.ghost`, `.sm`, `.big`), keuzes als `.chip` met `aria-pressed`. Eén duidelijke hoofdknop per scherm.
- **Beweging** (naar de apple-design-principes, sectie "Gevoel" onderaan de CSS):
  - knoppen reageren al bij aanraken (`:active`, schaal 0.96; hiervoor is de lege `touchstart`-listener nodig op iOS);
  - een nieuw scherm (`.scherm-in`) of een nieuwe kaart (`.kaart-in`) komt kort in beeld, alleen bij een echt nieuw scherm of nieuwe kaart (`laatsteScherm`/`laatsteKaart`, `q.stap`);
  - na het slepen glijden de tegels naar hun plek (`tegelPlekken` + `laatLanden`, FLIP). Zet bij de omkeerstap `transition:none`, anders vangt de knopovergang die op;
  - voorbij de rand van de pagina geeft een gesleepte tegel steeds minder mee (`rubber()`);
  - zwevende balken (`.kiesbalk`, `.koppelbar`) zijn doorschijnend met `backdrop-filter`.
- Respecteer altijd `prefers-reduced-motion` (alleen faden, niet schuiven of schalen) en `prefers-reduced-transparency` (balken effen).
- Animaties mogen nooit invoer blokkeren. `render()` doet niets tijdens het slepen.
- Bewust niet gedaan: vegen bij het oefenen, een Apple-achtig lettertype of overal glas, animatiebibliotheken.

## Gebarencentrum

Woorden kunnen een link naar een gebaar hebben (`links`, `mijn` = gekozen voorbeeld). "Zoek voorbeeld" opent `ow.gebarencentrum.nl`. Komt ze terug, dan staat onderin een balk om de gekopieerde link te plakken (`koppelBar`, `S.pending`).

## Hosting

- **Cloudflare Pages**, project `nmg-oefenen`, gekoppeld aan GitHub (alleen geselecteerde repo's). Elke push naar `main` gaat vanzelf online.
  - Adressen: `https://nmg.bamaloe.nl` (hoofdadres) en `https://nmg-oefenen.pages.dev`.
  - Build command: `mkdir -p public && cp -r index.html sw.js manifest.webmanifest icons public/`, output directory `public`. Zo komen alleen de app-bestanden online en niet `CLAUDE.md`/`README.md`. **Nieuw bestand dat de app nodig heeft? Zet het in dit build command** (in het Cloudflare-dashboard, Settings > Build).
  - Onbekende paden geven `index.html` terug (geen 404).
- **DNS**: domein `bamaloe.nl` staat bij mijn.host (DNS blijft daar). Record `CNAME nmg -> nmg-oefenen.pages.dev`. Er is een wildcard-A-record (`*`) naar de server van mijn.host; een nieuw subdomein zonder eigen record komt daar uit (zonder https). Nieuwe records bij mijn.host zijn binnen enkele minuten actief.
- Verhuisd van GitHub Pages op 20 december 2026. Nog te doen: zijn vrouw zet haar back-up terug op `nmg.bamaloe.nl` en vervangt de snelkoppeling. Pas daarna GitHub Pages uitzetten en de repo privé maken (de Cloudflare-koppeling blijft werken).
- Nooit de Workers-route gebruiken: die geeft `*.barry-f41.workers.dev`, met zijn naam erin.
