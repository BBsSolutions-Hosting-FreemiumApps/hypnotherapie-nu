# hypnotherapie-nu — conceptdemo

Conceptdemo voor Hypnotherapie Nynke Muntendam (Schipborg/Groningen): een herbouw van de bestaande site hypnotherapie.nu met exact dezelfde teksten, in een nieuwe structuur en vormgeving op de BBs Site-basis.

**Live (conceptdemo):** https://bbssolutions-hosting-freemiumapps.github.io/hypnotherapie-nu/ — GitHub Pages vanaf main, / (root); private repo met publieke pagina.

## Uitgangspunten

- Alle teksten komen één-op-één van het origineel (hypnotherapie.nu); navigatie-, knop- en FAQ-vraaglabels zijn nieuw. Een notice-balk boven de header markeert de site als conceptdemo.
- Contactgegevens: 06-19803560 · info@hypnotherapie.nu · KvK 02068718 · Papiermolenlaan 3-15, 9469 TB 48 SCHIPBORG.
- Standaard one-pager volgens AGENTS.md (bron van waarheid): semantische HTML5, één css/style.css met :root-tokens en BEM-classes, geen JS-framework, geen CDN.
- Alleen het token-blok van css/style.css wijkt af van de basis (zacht paars palet); NOVAMIRA.md-cijfers gelden onverkort.

## Nog te doen vóór eventuele echte inzet

- og-image 1200x630, favicon.ico en apple-touch-icon (binair, niet via de API aan te maken).
- Privacyteksten laten controleren; [btw-id] in de footer aanvullen.
- Domeinkoppeling + _redirects van de oude site; daarna de go-live-checklist in AGENTS.md doorlopen.

## Lokaal preview

```bash
python3 -m http.server 8000
```

Of open de repo in een Codespace (devcontainer aanwezig; preview op poort 8000).
