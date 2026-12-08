v69 ALLEEN CODE — upload ALLEEN deze 2 bestanden naar de root van Tarot-app:
  - index.html
  - sw.js

v69 = "MASTER" — de volledige audit-overversie: alle code nagekeken, meerdere
skills uit de agentic-awesome-skills-collectie als audit-kader gebruikt
(WCAG-audit-patterns, ui-a11y, ui-states, ios-screens, webapp-testing),
en een PERMANENTE end-to-end testsuite toegevoegd aan de repo (test/e2e.py).

GEVONDEN & GEFIXT IN DEZE AUDIT
1) ACCU-BUG (de grootste vondst): de oude sterrenhemel-canvas stond al
   sinds de rebrand op display:none, maar de animatieloos tekende
   NOG STEEDS 60x per seconde sterren + vallende-ster-gradients op dat
   onzichtbare canvas. Nu volledig uit: geen CPU-wakeups meer, koeler
   en soepeler op je iPhone.
2) SWIPE-BACK (ios-screens skill): vanaf de linkerrand naar rechts
   vegen sluit een subscherm — het gebaar dat je van iOS verwacht.
   Werkt op elk subscherm (vraag, kaarten, uitleg, kaartdetail, quiz,
   combinatie-check).
3) INPUTS (ios-screens skill): alle invoervelden hebben nu
   autocomplete="off", juiste autocapitalize en enterkeyhint
   (Zoeken/Volgende/Klaar) — geen vreemde iOS-suggesties meer bij
   namen of vragen.
4) EMPTY-STATES MET ACTIE (ui-states skill):
   - Geschiedenis leeg: serif-titel + uitleg + gouden knop "✦ Kies
     een legging" (brengt je direct naar home)
   - Bibliotheek zoeken zonder resultaat: "Wis zoekopdracht"-knop
5) WCAG 2.2 (wcag-audit-patterns + ui-a11y skills):
   - prefers-reduced-motion: wie beweging beperkt heeft gezet,
     krijgt een rustige app (animaties uit)
   - :focus-visible gouden focus-ringen op alle knoppen (iPad+toets)
6) PRESTATIES: tabbalk-blur 18px -> 12px, gekozen-balk is solide
   (geen backdrop-filter meer) — minder werk per frame tijdens scrollen.

GEMETEN (permanente suite: python3 test/e2e.py — 41 checks)
   Dev-build én dist-build v69: 41/41 geslaagd.
   Omvat: home-in-één-opslag, rail vast onderaan (932=932), 78/78 kaarten
   met kernzin + affirmatie + astro/timing, zin-per-regel (1300+),
   skim-bolds (min 4/kaart), 9 secties in volgorde, geschiedenis-thumbs,
   journaal-flow (schrijven + opslaan), combinatie-check, quiz-flow,
   empty-states met werkende CTA's, reduced-motion, 0 JS-errors, beide
   thema's. Contrast: 0 fails op home/meer/kaartdetail in Espresso én
   Papier. Spellingsscan over alle NL-teksten: 0 fouten.

Upload: ALLEEN index.html + sw.js naar de repo-root, app op iPhone
volledig sluiten en opnieuw openen. (v68 was een tussentijdse bak —
v69 is de complete MASTER met alles erin.)
