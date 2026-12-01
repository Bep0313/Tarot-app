v67 ALLEEN CODE — upload ALLEEN deze 2 bestanden naar de root van Tarot-app:
  - index.html
  - sw.js

v67 = "LEESBARE LINT" — de kaartbetekenissen zijn nu dyslexie-vriendelijk
ingericht. Gebaseerd op wat er bewust werkt bij leesproblemen:
korte eenheden, veel lucht, rustige regels, duidelijke volgorde.

1) ZIN-PER-REGEL (de grootste verandering)
   Elke zin in elke betekenis staat op z'n eigen regelletje met lucht
   ertussen (.zin + .zin = 0.66em). Je oog hoeft nooit meer binnen een
   dichte tekstzee te zoeken waar de vorige zin ophield — het ritme is:
   lees zin, pauze, volgende zin. Werkt in:
   - Wat je ziet / In het kort / In het echt (sectie 01)
   - ▲ Rechtop / ↧ Ondersteboven (sectie 02)
   - Rechtop & ondersteboven voluit (sectie 05)
   - Op de kaart-symbolen (sectie 06)
   - In het echte leven / Vaak samen met
   - En in de uitleg van een reading (betekenis + in het echte leven)
   Gemeten: 1.316 zinnen over 78 kaarten, 78/78 kaarten, 0 kapotte tags,
   alle 1.327 goud-glans-bolds intact. "bijv." en afkortingen blijven
   netjes binnen hun zin (split pas na .!?… als er een hoofdletter
   volgt).

2) RUSTIGERE REGELS (dyslexie-richtlijnen)
   - Regelhoogte 1.65 → 1.78 voor alle betekenisteksten
   - Letterafstand +0.012em, woordafstand +0.04em (woorden springen
     meer uit elkaar)
   - Maximale regellengte ~44 tekens (max-width: 44ch) — het oog
     verliest de regel niet meer
   - Meer tussenruimte tussen blokken (10 → 12px) en secties (22 → 26px)

3) VOLGORDE & STRUCTUUR (al sinds v63, nu met meer lucht)
   01 Zo werkt deze kaart → 02 Betekenis rechtop & omgekeerd →
   03 Waar raakt deze kaart je (liefde/werk/geld/familie/vriendschap) →
   04 Wat te doen → 05 Diepere laag → 06 Op de kaart → 07 Herkenbaar →
   08 Vaak samen met → 09 In je journaal.

GEMETEN: dist-build v67: 78/78 kaarten, 1.316 zinsblokjes, 78 kernzinnen,
1.327 <b> + 668 <strong>, 0 JS-errors, contrast 0 fails in Espresso én
Papier.

Upload: ALLEEN index.html + sw.js naar de repo-root, app op iPhone
volledig sluiten en opnieuw openen.
