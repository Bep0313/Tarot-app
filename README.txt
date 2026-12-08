v71 ALLEEN CODE — upload ALLEEN deze 2 bestanden naar de root van Tarot-app:
  - index.html
  - sw.js

v71 = "DE KIN IS ECHT WEG" — de balk onderaan zweeft nu niet meer 59px
boven de onderrand van je scherm (gemeten in je eigen v70-screenshot:
tabbalk eindigde op css-y 873, scherm is 932).

OORZAAK (iOS 27 home-screen webapp): in een home-screen webapp is
window.innerHeight (873) kleiner dan het echte scherm
(screen.height/devicePixelRatio = 932). position:fixed;bottom:0 plakt
aan innerHeight, dus bleef er een lege "kin" van 59px onder de balk
staan die met env(safe-area-inset-bottom) niet te zien was.

FIX: nieuwe JS-functie syncChin() meet het gat
(--chin = max(0, screen.height/dpr - innerHeight)) en de tabbalk
schuift daarmee door naar de echte onderrand:
  #tabbalk { bottom: calc(-1 * var(--chin, 0px));
             padding-bottom: calc(var(--safe-bottom) + 4px + var(--chin, 0px)); }
De labels blijven op dezelfde hoogte (padding compenseert), de balk
loopt visueel door tot de allerlaatste pixel. Ook toegepast op de
bodem-fade (#schermen::after), de toast en de scroll-afstand van alle
schermen. In klassieke standalone (innerHeight == screen) is --chin 0
en verandert er niets.

GETEST in Playwright met jouw exacte situatie nagebootst
(viewport 430x873, screen 430x932, dpr 3):
  --chin = 59px, tabbalk bottom = 932 = screen hoogte  ✓
  labels op css 807 (ongewijzigd) ✓
  bodemrij van de screenshot is nu tab-achtergrond (25,18,9) ✓
  klassieke standalone 430x932: --chin = 0, onveranderd ✓

v70 zit ook in v71: leesbare legging-rijen (1 kolom, geen afgekapte
tekst, 17px namen), clamped safe-area's, solid tabbalk.

Suite: 46 checks — dev én dist 46/46, 0 JS-errors.

Upload: ALLEEN index.html + sw.js naar de repo-root, app op iPhone
volledig sluiten en opnieuw openen.
