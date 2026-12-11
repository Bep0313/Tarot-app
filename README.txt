v74 ALLEEN CODE — upload ALLEEN deze 2 bestanden naar de root van Tarot-app:
  - index.html
  - sw.js

v74 = "SKILL-OVERHAUL" — volledige audit met skills uit de map op de
laptop (agentic-awesome-skills: frontend-security-coder, wcag-audit,
ui-a11y, HIG tab-bars/ios-screens, qa webapp-testing) én van GitHub
(addyosmani/web-quality-skills: accessibility + performance checklists).

GEVONDEN & GEFIXT
1) VEILIGHEID (frontend-security-coder): gebruikersinput (eigen legging-
   namen, vragen, notities, tags) ging onbeschermd in innerHTML. Nieuwe
   esc()-helper; toegepast op legging-lijst, geschiedenis-rijen en het
   eigen-leggingen-overzicht. Test: legging met "<b>Boem</b>" rendert als
   tekst, niet als HTML.
2) WCAG 2.2 heading-order: bibliotheek-sectiekoppen (Grote Arcana etc.)
   waren h3 recht onder h1 → nu h2. Axe-core: 0 violations op álle
   schermen (voorheen 1).
3) TIK-DOELEN (HIG 44pt / WCAG 2.5.8): het ×-kruisje van de melding
   (~19px) en de verwijderknop in geschiedenis (~26px) hadden te kleine
   tikzones → beide nu ≥44px, visueel ongewijzigd (negatieve marges).
4) GECONTROLEERD EN AL GOED: lees()/import zitten in try/catch (app
   crasht nooit op kapotte opslag), kaart-foto's zijn lazy + alt +
   fallback, geen dubbele id's, geen naamloze iconknoppen.

TESTEN
   - axe-core live-audit: 0 violations (home, bibliotheek, journaal,
     geschiedenis, meer, reading-flow) — test/axe_audit.py toegevoegd
   - Suite nu 52 checks — dev én dist 52/52, 0 JS-errors. Nieuw:
     injectie-test + heading-check.
   - chin-fix (v71-73) onveranderd actief: tabbalk tot de echte onderrand.

Upload: ALLEEN index.html + sw.js naar de repo-root, app op iPhone
volledig sluiten (wegvegen uit app-overzicht) en opnieuw openen.
