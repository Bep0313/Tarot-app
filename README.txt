v70 ALLEEN CODE — upload ALLEEN deze 2 bestanden naar de root van Tarot-app:
  - index.html
  - sw.js

v70 = "LEESBAAR & STrak" — gefocust op de twee grootste klachten:
(1) de legging-pagina was onleesbaar (tekst afgekapt, te klein), en
(2) er zat een grote lege "kin" onder de menubalk.

GEMETEN AAN DE HAND VAN JE EIGEN SCREENSHOT (1290x2796, iPhone 15 Pro Max):
- titel begon op css-y ~36 (onder/tegen de statusbalk) → env(safe-area-inset-top)
  rapporteerde daar 0
- onder de tablabels zat ~100px plat lege achtergrond → env(safe-area-inset-bottom)
  rapporteerde daar een veel te grote waarde, en de balk had dezelfde kleur als
  de pagina, dus leek het een losse balk met dode ruimte eronder

GEFIXT IN v70
1) VEILIGE ZONES MET CLAMP: --safe-top: clamp(47px, env(...), 62px) en
   --safe-bottom: clamp(20px, env(...), 40px). Ongeacht wat iOS rapporteert:
   altijd genoeg ruimte voor de statusbalk boven, nooit een meg Chin onder.
   Overal in de app vervangen (schermen, popups, FAB, rail, toast).
2) TABBALK IS NU EEN ECHTE BALK: solid achtergrond (#191209, in licht thema
   #E4D7BC), duidelijke bovenrand + schaduw, geen blur meer. De balk loopt
   nu zichtbaar door tot de allerlaatste pixel van het scherm — de
   home-indicator-zone zit IN de balk in plaats van eronder. Tab-labels
   11.5px → 12px, tab-hoogte 48px.
3) LEGGING-LIJST VOLLEDIG LEESBAAR (dyslexie-vriendelijk):
   - 1 kolom lijsrijen op iPhone (2 kolommen op iPad/vanaf 700px breed)
   - GEEN afgekapte tekst meer: line-clamp en ellipsis eruit, hyphens:auto
     eruit (geen afgebroken woorden als "Verle-den")
   - naam 14px → 17px serif, cuando-tekst 11.5px → 13px, regelhoogte 1.45
   - rijen 58px+ hoog, badge 12px, meer padding (13/14px)
   - contrast van secundaire tekst op kaart: 8.0:1 (WCAG AAA)
4) GLOBAAL LEESBAarder: --sec in nacht #B5A48D → #C6B69E (lichter), in dag
   #6E604E → #5C5040 (donkerder); body line-height 1.55 + 0.008em letter-
   spacing; alle 11px-teksten → 13px, alle 11px-labels → 12px.

GEMETEN (permanente suite: python3 test/e2e.py — nu 45 checks)
   Dev-build én dist-build v70: 45/45 geslaagd, 0 JS-errors.
   Nieuw in de suite: "geen afgekapte tekst in legging-rijen",
   "legging-rijen minstens 58px", "tabbalk kleeft aan de onderrand",
   "tabbalk compact (geen kin)", "tabbalk vaste opaque achtergrond".
   Gemeten in Playwright op 430x932 (iPhone 15 Pro Max): tabbalk bottom=932
   (= innerHeight), hoogte 81px, titel start op 97px (was ~36px).

Upload: ALLEEN index.html + sw.js naar de repo-root, app op iPhone
volledig sluiten en opnieuw openen.
