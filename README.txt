v66 ALLEEN CODE — upload ALLEEN deze 2 bestanden naar de root van Tarot-app:
  - index.html
  - sw.js

v66 = "DE BALK-BUG VOORGOED VOORBIJ" — de structurele oplossing voor de
balk-die-in-het-midden-van-het-scherm-hangt klacht (die ook gold voor
andere raar geplaatste zwevende elementen).

WAT ER AAN DE HAND WAS
  De balk met je gekozen kaarten ("1 van 1 gekozen / Naar de uitleg")
  stond als position:fixed onderin het beeld. Op iOS Safari bevriezen
  fixed elementen tijdens het scrollen van deze app-architectuur
  (fixed #app met scrollende schermen erin): de balk "verliest" zijn
  anker en blijft ergens in het midden over de kaarten hangen. Vandaar
  de rode cirkels op je screenshots.

DE OPLOSSING (geen tricks, gewoon weg van position:fixed)
  1) De gekozen-balk is verhuisd: van zwevende overlay naar een echte
     rail ONDERAAN het kaartenscherm zelf, in de normale document-flow.
     Hij kan fysiek niet meer "verplaatsen" — hij is onderdeel van het
     scherm, zoals een keukenblad onderdeel van de keuken is.
  2) Het kaartenscherm is nu een flex-rail: kop boven, kaarten-grid
     scrollt in z'n eigen bak, balk staat er altijd onderaan vast.
     Groot voordeel: de balk overlapt NOOIT meer kaarten — de kaarten
     scrollen boven hem, niet onder hem door.
  3) Zelfde patroon voor het Journaal: de lijst scrollt in z'n eigen
     bak en de "+ Invoer van vandaag"-knop zweeft absolute binnen het
     stille scherm (bleef voorheen ook fixed).
  4) "Ververs de app"-knop in Meer (bij Je data): haalt in één tik alle
     oude caches leeg en herlaadt de app vers — voor het geval je iPhone
     ooit een oude versie vasthoudt.

GEMETEN (dev én dist-build v66, 430x932)
  - Balk: position:relative, bottom exact 932 (= schermrand), 93px hoog,
    binnen het kaartenscherm — vast onderaan bij 1, 2 en 3 kaarten.
  - Grid scrollt zelfstandig (6061px content in 687px bak).
  - Naar de uitleg + terug werkt; popScherm wisselt netjes.
  - Journaal-FAB blijft exact op zijn plek tijdens scrollen (800→800).
  - Dist-smoke: 78/78 kaarten, 78 kernzinnen, 1.327 <b> + 668 <strong>,
    0 JS-errors, versie 66.

Upload: ALLEEN index.html + sw.js naar de repo-root, app op iPhone
volledig sluiten en opnieuw openen. Zie je daarna nog iets raars:
Meer → "Ververs de app (cache legen)".
