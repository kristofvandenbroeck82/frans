# Franse Flitsen

Progressive Web App om Franse woordjes te oefenen, gericht op het niveau van het 5de leerjaar. Werkt in de browser en is installeerbaar als app-icoon op Android.

## Concept

- Elk **hoofdstuk** ("schrift") bevat Frans/Nederlandse woordparen, onderverdeeld in **3 reeksen**.
- De gebruiker importeert woordenlijsten zelf via een CSV-bestand, of ze worden automatisch ingelezen uit de `woordenlijsten/`-folder bij het opstarten — geen backend nodig.
- Oefenvormen per sessie, willekeurig gemixt uit de types die de gebruiker heeft aangevinkt: meerkeuze, typen (Nederlands en/of Frans apart instelbaar), flashcards. Daarnaast is de vertaalrichting instelbaar (FR → NL en/of NL → FR, standaard beide aan).
- **Gemengde reeks**: naast reeks 1/2/3 apart oefenen, kan je ook een sessie starten met een zelf instelbaar aantal (standaard 30) willekeurige woorden uit zelf gekozen reeksen van een hoofdstuk door elkaar.
- **Foute woorden herhalen**: na elke sessie kan je meteen enkel de fout beantwoorde woorden opnieuw oefenen, zonder de rest.
- Antwoorden bij de typ-oefening worden flexibel vergeleken: hoofdletters, accenten, leestekens en spaties spelen geen rol (bv. "ecole" telt als goed voor "école"); echte tikfouten (verkeerde/ontbrekende letters) blijven wel fout.
- Gamification in Duolingo-stijl: XP per goed antwoord, streakbonus, dagstreak (🔥), niveaus, 1-3 sterren per reeks op basis van score, en een **stickerbeloningsysteem** (elk nieuw niveau levert een willekeurige, unieke sticker op).
- De speler geeft bij het eerste gebruik een naam op (wijzigbaar nadien via de gebruikerspagina), zodat de app persoonlijker aanvoelt.
- Alle data (woordenlijsten + voortgang + instellingen + gebruikersnaam) wordt lokaal opgeslagen via `localStorage` — blijft bewaard na herladen, werkt offline.

## Status

MVP werkt end-to-end: CSV-import (manueel + automatisch uit een folder), instelbare oefenvormen (meerkeuze/flashcards/typen NL/typen FR), instelbare gemengde reeks (aantal + reeksselectie), foute-woorden-herhaling, scoring, XP/niveau/streak, stickerbeloningsysteem per niveau, gebruikersnaam (eerste-gebruik-scherm + wijzigbaar), cache-beheer (woordenlijst wissen met behoud van voortgang), PWA-installatie (manifest + service worker + iconen).

Nog **niet** geïmplementeerd (zie Roadmap): cloud-opslag/sync over meerdere toestellen, echte spaced-repetition over meerdere sessies/dagen heen (de huidige "foute woorden herhalen" is enkel een directe herhaling meteen na één sessie, geen langetermijn-tracking), geluid/animatie bij feedback.

## Bestandsstructuur

```
frans/                    # repo-root
├── PROJECT.md            # dit document
└── web/                  # alles wat effectief gehost/geserveerd wordt (serve-root!)
    ├── index.html          # volledige app: HTML + CSS + JS (vanilla JS, geen framework)
    ├── manifest.json        # PWA-manifest (naam, iconen, themakleur, standalone display)
    ├── service-worker.js    # precachet de app shell bij install, en cachet daarna elke same-origin GET-request opportunistisch (stale-while-revalidate) — dus ook woordenlijsten/*.csv en index.json, niet enkel de precache-lijst
    ├── woordenlijsten/       # CSV-bestanden die automatisch ingelezen worden bij opstart
    │   └── index.json       # lijstje bestandsnamen die ingelezen moeten worden
    ├── stickers/             # sticker-afbeeldingen voor het beloningsysteem
    │   └── index.json       # index met {id, bestand, naam} per sticker
    └── icons/
        ├── icon-192.png
        ├── icon-512.png
        └── icon-maskable-512.png
```

⚠️ Belangrijk voor een nieuwe sessie: `index.html` staat **niet** in de repo-root maar in `web/`. Bij lokaal testen moet de server (of het pad in commando's/tools) naar de map `web/` wijzen, niet naar de repo-root.

Geen build step, geen package.json — puur statische bestanden. Kan direct geserveerd worden door eender welke statische host (GitHub Pages, Netlify, Vercel, Firebase Hosting, ...) door de inhoud van `web/` te publiceren (niet de repo-root).

⚠️ Let op: de service worker vereist **https** (of `localhost`). Lokaal openen via `file://` werkt voor het testen van de app-logica, maar niet voor installatie/offline-gedrag, en ook niet voor de `fetch()`-calls van de automatische CSV-import — daarvoor moet er gehost worden of lokaal via een echte HTTP-server geserveerd worden (zie "Lokaal ontwikkelen/testen" hieronder).

## Lokaal ontwikkelen/testen

Er is geen dev-server ingebakken (geen npm/build step). Om de app lokaal te testen met werkende service worker + automatische CSV-import:

- **Makkelijkst in VSCode**: extensie "Live Server" (`ritwickdey.liveserver`) of Microsoft's "Live Preview" (`ms-vscode.live-server`) installeren, rechtsklikken op `web/index.html` → "Open with Live Server". Serveert op `http://127.0.0.1:...` met live-reload.
- **Met Node.js** (indien geïnstalleerd): `npx serve web` of `npx http-server web` vanuit de repo-root.
- **Met Python** (indien geïnstalleerd): `cd web && python -m http.server 8080`.

Belangrijk: de server moet wijzen naar de map `web/`, niet naar de repo-root, anders kloppen de paden (`woordenlijsten/index.json`, `icons/...`, `service-worker.js`) niet. Test nooit via `file://` — service worker registratie en de `fetch()`-calls voor automatische import werken dan niet of onbetrouwbaar.

## Architectuur & codeoverzicht (`web/index.html`)

Alles — HTML, CSS, JS — zit in dit ene bestand. Geen modules, geen framework, geen virtuele DOM: elke statuswijziging roept `render()` aan, die de volledige `#app`-container herschrijft met een template-string (`innerHTML =`).

**Globale state** (module-scope `let`-variabelen, bovenaan het script):
- `woordenlijst` — alle hoofdstukken/reeksen/woorden. Persistent (`frans-flitsen:woordenlijst`).
- `voortgang` — XP, dagstreak, sterren per (pseudo-)reeks, en `stickers: {toegekend, niveauBeloond}` voor het stickerbeloningsysteem. Persistent (`frans-flitsen:voortgang`).
- `instellingen` — aangevinkte oefenvormen en vertaalrichtingen, gemengde-reeks-selectie en het aantal woorden voor de gemengde reeks (`gemengdAantal`, standaard 30). Persistent (`frans-flitsen:instellingen`).
- `gebruiker` — `{ naam }` van de speler. Persistent (`frans-flitsen:gebruiker`).
- `route` — `{ naam, ...extra }`, bepaalt welk scherm getoond wordt. **Niet persistent** (reset naar `{naam:'home'}` bij herladen, of naar `{naam:'welkom'}` zolang er nog geen `gebruiker.naam` bekend is).
- `sessie` — de actieve/laatst-afgelopen oefensessie (`{ hId, reeksNr, vragen, index, ... }`). **Niet persistent**, enkel in-memory tijdens/na een oefensessie.
- `laatsteUploadMelding`, `laatsteAutoImportMelding`, `laatsteGebruikerMelding` — eenmalige banner-tekst voor resp. het uploadscherm, het beginscherm en de gebruikerspagina, na weergave weer op `null` gezet.
- `stickerCatalogus` — alle beschikbare stickers, geladen uit `stickers/index.json`. **Niet persistent**, opnieuw opgehaald bij elke opstart.
- `stickerPopupHuidige`, `stickerPopupWachtrij` — sturen de sticker-verdiend-popup (zie hieronder). **Niet persistent**.

**Routing**: `gaNaar(naam, data)` zet `route = {naam, ...data}` en roept `render()` aan. `render()` (helemaal onderaan) is een simpele `if/else`-keten op `route.naam` die de juiste `renderX()`-functie aanroept en het resultaat in `#app` zet. Schermen: `welkom`, `home`, `gebruiker`, `hoofdstuk`, `upload`, `oefening`, `resultaat` → resp. `renderWelkom()`, `renderHome()`, `renderGebruiker()`, `renderHoofdstuk()`, `renderUpload()`, `renderOefening()`, `renderResultaat()`. Als `stickerPopupHuidige` gezet is, wordt bovenop de huidige route ook `renderStickerPopup()` getoond (een fixed overlay, geen aparte route).

**Gebruikersregel**: `renderGebruikersregel()` tekent een vaste regel (gebruikersnaam links, XP- en dagstreak-pil rechts) die op **elk** scherm verschijnt — zowel binnen `renderTopbar()` (gebruikt door `home`/`hoofdstuk`/`upload`/`gebruiker`/`resultaat`) als los toegevoegd in `renderOefening()`, dat zijn topbar niet via `renderTopbar()` opbouwt. Enkel de uitgebreide niveaubalk (`.lvl-bar-wrap`) blijft beperkt tot `home`. Enkel `renderWelkom()` toont deze regel niet (er is dan nog geen `gebruiker.naam`).

**Functieoverzicht** (namen zijn stabiel, gebruik `grep`/zoeken in `index.html` in plaats van regelnummers — die verschuiven bij elke wijziging):

| Categorie | Functies |
|---|---|
| Opslag | `laadAlles`, `bewaarWoordenlijst`, `bewaarVoortgang`, `bewaarInstellingen`, `bewaarGebruiker`, `wisWoordenlijst` |
| Instellingen-toggles | `wisselOefenvorm`, `wisselRichting`, `wisselGemengdReeks`, `wijzigGemengdAantal` |
| Gebruiker | `startMetNaam` (eerste keer, welkomstscherm), `wijzigNaam` (nadien, gebruikerspagina) |
| Helpers | `slug`, `schud` (Fisher-Yates shuffle), `normaliseer` (case/accent/leesteken/spatie-ongevoelig maken) |
| Voortgang-lookups | `hoofdstukLijst`, `voortgangHoofdstuk`, `voortgangReeks`, `xpVoorNiveau`, `niveauInfo`, `vandaagStr`, `werkStreakBij` |
| CSV-import | `verwerkCsv` (kern: parsen + dedup + toevoegen), `downloadVoorbeeld`, `csvBestandGekozen` (manuele upload), `autoImporteerWoordenlijsten` (folder-import bij opstart) |
| Stickers | `laadStickerCatalogus` (haalt `stickers/index.json` op), `renderStickerPopup`, `volgendeStickerPopup` |
| Navigatie | `gaNaar` |
| Sessie opbouwen/afhandelen | `bouwVragen`, `startSessie`, `startFoutenSessie`, `huidigeVraag`, `beantwoordMc`, `beantwoordTyp`, `flashcardOordeel`, `draaiFlashcard`, `verwerkAntwoord`, `volgendeVraag`, `eindeSessie` (kent ook nieuwe stickers toe bij niveaustijging) |
| Icoontjes | `iconVlam`, `iconSter` |
| Render (schermen) | `renderTopbar`, `renderGebruikersregel` (naam+XP+streak, op elk scherm), `renderWelkom`, `renderGebruiker`, `renderHome`, `renderHoofdstuk`, `renderUpload`, `renderOefening`, `renderResultaat`, `render` (dispatcher, helemaal onderaan) |

**Conventies om te bewaren bij verder werken aan deze app**:
- Alle identifiers, UI-teksten en meldingen zijn **Nederlands** (bv. `bewaarX`, `renderX`, `wisselX`) — nieuwe code volgt dezelfde naamgeving en taal.
- Geen build step, geen `package.json`, geen externe JS-bestanden — blijf bij één `index.html` tenzij expliciet gevraagd om te splitsen.
- Moderne vanilla ES6+ features worden vrij gebruikt (template literals, arrow functions, `async`/`await`, `fetch`, Unicode-regex property escapes zoals `\p{L}`/`\p{M}` met de `u`-flag) — geen transpilatie, dus enkel gebruiken wat evergreen browsers (recente Chrome/Edge/Firefox/Safari) native ondersteunen.
- Minimale/geen comments in de code, enkel waar de reden niet-vanzelfsprekend is.
- Reeks-sleutels (`reeksNr`) zijn overal generiek behandeld als object-key (`voortgangReeks`, `hoofdstuk.reeksen[...]`) — nieuwe pseudo-reeksen (naar het voorbeeld van `'gemengd'` en `'herhaling'`) kunnen zonder verdere aanpassingen overal doorheen, zolang de woordenbron in `startSessie`/een nieuwe startfunctie correct wordt opgebouwd.

## Data-formaat (CSV-import)

Verwachte kolommen, komma-gescheiden, met header:

```csv
hoofdstuk,reeks,frans,nederlands
Hoofdstuk 1 - Op school,1,le stylo,de pen
Hoofdstuk 1 - Op school,1,le cahier,het schrift
Hoofdstuk 1 - Op school,2,la chaise,de stoel
```

- `hoofdstuk`: vrije tekst, wordt omgezet naar een interne id (slug) — rijen met dezelfde naam komen in hetzelfde hoofdstuk terecht.
- `reeks`: moet `1`, `2` of `3` zijn.
- `frans` / `nederlands`: de woordparen.

Import gebeurt via PapaParse (CDN, `cdnjs.cloudflare.com/.../papaparse.min.js`) in `verwerkCsv()` in `index.html`. Nieuwe imports **vullen aan** op bestaande hoofdstukken; woorden die (op fr+nl na trim/lowercase) al in dezelfde reeks staan, worden overgeslagen — herhaalde imports (manueel of automatisch) verdubbelen dus niet.

### Automatische import uit een folder

Bestanden in `web/woordenlijsten/` worden bij elke opstart automatisch ingelezen (`autoImporteerWoordenlijsten()` in `index.html`), zonder dat de gebruiker iets moet uploaden. Omdat de app geen backend heeft en de browser een folder niet zelf kan "listen", houdt `web/woordenlijsten/index.json` een lijstje bestandsnamen bij:

```json
["hoofdstuk1.csv", "hoofdstuk2.csv"]
```

Om een nieuwe woordenlijst automatisch te laten inladen: zet het CSV-bestand in `web/woordenlijsten/` en voeg de bestandsnaam toe aan `index.json`. Elk bestand wordt via dezelfde `verwerkCsv()`-logica en dedup verwerkt als een manuele upload.

Huidige inhoud van `web/woordenlijsten/index.json`: `["5_A.csv","5_B.csv","5_Opdrachten.csv"]`. `5_A.csv` en `5_B.csv` zijn schrift A en B; bij B komen de reeksen overeen met de modules op de kaartjes (M4 = reeks 1, M5 = reeks 2, M6 = reeks 3). `5_Opdrachten.csv` bevat klasinstructies (zoals "Voeg toe.", "Kies.") in een eigen hoofdstuk "Opdrachten", reeks 1.

### Cache wissen

Op het scherm "Woordenlijst toevoegen" (bereikbaar via het ⚙️-knopje rechtsboven op het beginscherm) staat een knop "Woordenlijst-cache wissen" (`wisWoordenlijst()` in `index.html`). Die reset enkel `woordenlijst` (alle schriften/reeksen/woorden, zowel manueel geïmporteerd als automatisch ingeladen) en de bijhorende `localStorage`-sleutel — `voortgang` (XP, dagstreak, sterren) blijft volledig ongemoeid. Handig om een foutieve/verdubbelde import weg te gooien zonder XP te verliezen; bij de volgende opstart worden de CSV's uit `woordenlijsten/index.json` gewoon opnieuw automatisch ingeladen.

## Opslagstructuur (localStorage)

Vier sleutels:

- `frans-flitsen:woordenlijst` →
  ```
  { hoofdstukken: { [id]: { naam, volgorde, reeksen: { 1:[{fr,nl}], 2:[...], 3:[...] } } } }
  ```
- `frans-flitsen:voortgang` →
  ```
  {
    xpTotaal: number,
    streak: { dagen: number, laatsteDatum: "jjjj-m-d" },
    hoofdstukken: { [id]: { reeksen: { 1:{sterren,laatsteScore}, ... } } },
    stickers: { toegekend: string[], niveauBeloond: number }
  }
  ```
  `stickers.toegekend` is de lijst sticker-id's die de speler al gewonnen heeft (bron van waarheid om dubbele toekenning te vermijden); `niveauBeloond` is het hoogste niveau waarvoor al een toekenningspoging is gebeurd (start op 1). Zie "Stickerbeloningsysteem" hieronder.
- `frans-flitsen:instellingen` →
  ```
  { oefenvormen: { mc: boolean, flashcard: boolean, typNl: boolean, typFr: boolean }, richtingen: { frNl: boolean, nlFr: boolean }, gemengdReeksen: { 1: boolean, 2: boolean, 3: boolean }, gemengdAantal: number }
  ```
  `oefenvormen` bepaalt welke oefenvormen meegenomen worden bij het opbouwen van een sessie (`startSessie()`); instelbaar via het blok "Oefenvormen" boven "Kies een reeks". Standaard staan meerkeuze, flashcards en typen (Nederlands) aan, typen (Frans) uit.

  `richtingen` bepaalt in welke vertaalrichting(en) gevraagd wordt (FR → NL = `frNl`, NL → FR = `nlFr`); instelbaar via de twee vakjes onder de oefenvormen, standaard allebei aan. Typen (Nederlands) bestaat enkel in FR → NL en typen (Frans) enkel in NL → FR, dus die vallen weg als hun richting uit staat. Blijft er geen enkele combinatie over, dan verschijnt er een melding en verdwijnen de Start-knoppen.

  `gemengdReeksen` bepaalt welke reeksen (1/2/3) meetellen voor de "Gemengde reeks"-optie; instelbaar via de reeks-vinkjes op datzelfde blok. Standaard staan alle 3 reeksen aan. `gemengdAantal` bepaalt hoeveel willekeurige woorden daaruit getrokken worden (standaard 30), instelbaar via een getalveld naast diezelfde vinkjes.
- `frans-flitsen:gebruiker` →
  ```
  { naam: string|null }
  ```
  Wordt bij de allereerste opstart gevraagd via een blokkerend welkomstscherm (`route.naam==='welkom'`, zolang `naam` niet gezet is) en is nadien wijzigbaar via de gebruikerspagina (👤-icoontje links naast ⚙️ op het beginscherm).

## Design system

- **Kleuren**: `--paper #FBF6EA` (achtergrond, notitieblad), `--kaft #1F4B3F` (donkergroen, header/nav), `--rood #D64545` (foutfeedback), `--blauw #2F5D8A` (secundair/typ-oefening), `--goud #E8A93B` (XP/sterren), `--succes #4C9A5D` (juiste antwoorden).
- **Typografie**: koppen in "Baloo 2" (rond, speels), body in "Nunito" — beide via Google Fonts.
- **Visueel thema**: schoolschrift/notitieboekje-metafoor (hoofdstukken als "schriften" met spiraalbinding, correctierood voor foute antwoorden zoals een leerkrachtenpen).

## Gamification-logica (in `index.html`)

- 10 XP per juist antwoord, +5 XP bonus bij elke 3 juiste antwoorden op rij (`sessie.goedeStreak`).
- Niveau: oplopende drempel via `xpVoorNiveau(n) = 50 * n * (n-1)` (driehoeksgetal-formule) — elk niveau vraagt 100 XP meer dan het vorige (niveau 1→2 = 100 XP, 2→3 = 200 XP, 3→4 = 300 XP, ... niveau 10 in totaal 4500 XP). `niveauInfo()` zoekt het huidige niveau op door `xpVoorNiveau()` te vergelijken met `voortgang.xpTotaal` en geeft ook `nodigVoorNiveau` (XP-afstand tot het volgende niveau) en `procent` (voor de niveaubalk) terug.
- Dagstreak: vergelijkt `laatsteDatum` met vandaag/gisteren in `werkStreakBij()`.
- Sterren per reeks: ≥90% = 3, ≥70% = 2, ≥50% = 1, anders 0 — hoogst behaalde score per reeks blijft staan.
- `voortgangReeks(hId, reeksNr)` is reeks-sleutel-agnostisch: naast `1`/`2`/`3` gebruiken "Gemengde reeks" en "foute woorden herhalen" de pseudo-sleutels `'gemengd'` resp. `'herhaling'`, met hun eigen sterren/laatste-score, los van reeks 1/2/3. Ze tellen niet mee voor de "hoofdstuk compleet"-badge op het beginscherm (die telt enkel reeks 1+2+3 samen).

### Stickerbeloningsysteem

Elke keer het XP-niveau (`niveauInfo().niveau`) stijgt, wint de speler één willekeurige, nog-niet-gewonnen sticker uit `stickerCatalogus` (geladen uit `web/stickers/index.json` via `laadStickerCatalogus()`). Toekenning gebeurt in `eindeSessie()`, ná het bijtellen van de verdiende XP: er wordt in een `while`-lus doorgeteld van `voortgang.stickers.niveauBeloond` tot het nieuwe niveau, zodat ook een niveausprong van meer dan 1 (bv. door een grote XP-bonus) evenveel stickers oplevert. Per te belonen niveau wordt willekeurig gekozen uit de stickers die nog niet in `voortgang.stickers.toegekend` staan; is de catalogus nog niet geladen, dan wordt de poging overgeslagen en bij de eerstvolgende sessie opnieuw geprobeerd (`niveauBeloond` wordt dan niet verhoogd); zijn alle stickers al uitgedeeld, dan wordt `niveauBeloond` wel verhoogd maar zonder sticker toe te kennen.

Nieuw gewonnen stickers worden in een wachtrij gezet (`stickerPopupWachtrij`) en één voor één als overlay-popup getoond (`stickerPopupHuidige`, gerenderd door `renderStickerPopup()`) bovenop het scherm dat op dat moment actief is (typisch het resultaatscherm na een sessie). De volledige verzameling (gewonnen én nog-te-winnen, met slotje) is zichtbaar op de gebruikerspagina (`renderGebruiker()`, bereikbaar via het 👤-icoontje).

Sticker-afbeeldingen staan als losse bestanden in `web/stickers/` (huidige set: 50 eenvoudige SVG-placeholders met een Frans/school-thema, bv. `eiffeltoren.svg`, `croissant.svg`). Een sticker toevoegen of vervangen vereist geen codewijziging: bestand in de map zetten en een `{id, bestand, naam}`-object toevoegen aan `stickers/index.json` (`id` moet uniek zijn en verandert niet meer zodra spelers hem al gewonnen kunnen hebben, anders klopt de check tegen `voortgang.stickers.toegekend` niet meer).

### Sessie opbouwen (`startSessie`, `startFoutenSessie`, `bouwVragen`)

- `startSessie(hId, reeksNr)` bepaalt eerst de woordenbron: reeks 1/2/3 rechtstreeks, of bij `reeksNr==='gemengd'` een shuffle van max. `instellingen.gemengdAantal` (standaard 30) woorden uit de reeksen die aangevinkt staan in `instellingen.gemengdReeksen`.
- `bouwVragen(woorden, pool)` (gedeelde helper) bouwt per woord een vraag: het oefenvorm-type (`mc`/`flashcard`/`typ`) en de richting (Frans→Nederlands of Nederlands→Frans) worden samen willekeurig gekozen uit `bouwTypePool()`, een lijst van de toegelaten oefenvormen, elk met hun toegelaten richtingen (eerst wordt een oefenvorm gekozen, dan een richting, zodat de verhouding tussen de oefenvormen niet verandert) volgens `instellingen.oefenvormen` en `instellingen.richtingen` (meerkeuze/flashcards in elke aangevinkte richting, typen NL enkel in FR → NL, typen FR enkel in NL → FR). Diezelfde `bouwTypePool()` bepaalt in `renderHoofdstuk()` of er gestart mag worden. `pool` (alle woorden van het hoofdstuk) dient enkel om foute meerkeuze-opties te genereren.
- Bij flashcards gaat de app na "Ik wist het!" of "Nog niet gekend" meteen door naar de volgende vraag (`flashcardOordeel()` roept `volgendeVraag()` aan); er is geen feedbackbalk met "Verder" zoals bij meerkeuze en typen.
- `startFoutenSessie()` leest de zonet afgelopen sessie (`sessie.vragen.filter(v=>v.status==='fout')`) en start via dezelfde `bouwVragen()` een nieuwe sessie met enkel die woorden, onder de pseudo-reeks `'herhaling'`.

## Hosting-opties (getest/besproken)

1. **GitHub Pages** — gratis, maar vereist een **publieke** repo op het gratis GitHub-plan (private repo + Pages vraagt om upgrade).
2. **Netlify Drop** (`app.netlify.com/drop`) — gratis, geen account nodig, sleep de map erin, meteen een live link.
3. Cloud-sync (Firebase/Supabase) — nog niet geïmplementeerd, zie Roadmap.

## Roadmap / ideeën

- [ ] Cloud-opslag zodat voortgang meegaat over meerdere toestellen (bv. Firebase Firestore of Supabase, anonieme device-id of simpele login).
- [ ] "Moeilijke woorden"-modus: woorden die **over meerdere sessies/dagen heen** vaak fout beantwoord worden vaker herhalen (spaced repetition-achtig) — de bestaande "foute woorden herhalen" (`startFoutenSessie()`) doet dit nu enkel eenmalig, direct na één sessie, zonder geheugen over tijd.
- [ ] Geluidseffecten en kleine animatie bij goed/fout antwoord.
- [ ] Beheerscherm om woorden te verwijderen/bewerken zonder herimport.
- [ ] Eventueel: native wrapper via Capacitor voor een installeerbare .apk buiten de browser om.

## Bekende beperkingen

- Geen accountsysteem — de gebruikersnaam en voortgang zijn gebonden aan browser + toestel, niet aan een online account.
- Dedup bij CSV-import (en dus ook bij `normaliseer()`-gebaseerde matching in het algemeen) werkt op fr+nl na lowercase + verwijderen van accenten/leestekens/spaties; een aangepaste vertaling van een al bestaand woord wordt niet automatisch bijgewerkt, enkel genegeerd als "al aanwezig" of als extra rij toegevoegd.
- Typen is tolerant voor hoofdletters, accenten, leestekens en spaties, maar niet voor echte tikfouten — een verkeerde of ontbrekende letter telt nog steeds als fout.
- Automatische import (`woordenlijsten/index.json`) en de stickercatalogus (`stickers/index.json`) vereisen dat het bestand via http(s) geserveerd wordt; werkt niet bij lokaal openen via `file://`.
- "Foute woorden herhalen" is een eenmalige, directe herhaling van de zonet afgelopen sessie — er wordt niets over meerdere sessies/dagen heen bijgehouden over welke woorden een gebruiker structureel moeilijk vindt (zie Roadmap: "moeilijke woorden"-modus).
- De 50 stickers die nu in `stickers/` zitten zijn eenvoudige placeholder-SVG's, geen definitieve illustraties; ze kunnen zonder codewijziging vervangen worden (zie "Stickerbeloningsysteem"). Vanaf niveau 51 zijn alle stickers uitgedeeld en levert een niveaustijging voorlopig geen nieuwe sticker meer op.
