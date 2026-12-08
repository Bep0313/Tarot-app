v72 ALLEEN CODE — upload ALLEEN deze 2 bestanden naar de root van Tarot-app:
  - index.html
  - sw.js

v72 = "KIN ECHT WEG — multi-signal". Gemeten in de v71-screenshot: de balk
stopte op css 873 terwijl het zichtbare canvas 932 is; op iOS 27 home-screen
webapp rapporteert screen.height/dpr óók 873, dus de v71-chin (alleen
screen.height) werd 0. Daarom nu álle signalen:

1) syncChin() meet het gat met: 100lvh-probe (div met height:100lvh),
   screen.height/dpr, screen.availHeight/dpr, outerHeight, visualViewport,
   innerHeight → --chin = max(0, grootste - innerHeight).
   #tabbalk { bottom: calc(-1 * var(--chin)) } + evenveel extra padding-bottom,
   dus labels blijven staan en de balk loopt tot de echte onderrand.
2) body krijgt height:100lvh (min 100%) + position:relative, en
   body::after is een chin-vuller: position:ABSOLUTE (géén fixed — absolute
   schildert wél buiten het layout-viewport), bottom:0, height 96px+chin,
   background var(--tab-bg), z-index 39. Voor het geval --chin 0 blijft,
   kleurt deze strook het gat alsnog in de balk-kleur.
3) --tab-bg verplaatst naar body.licht-scope zodat de vuller in het lichte
   thema ook meekleurt (#E4D7BC).
4) Diagnostiek in Meer onder de versie: "scherm ih … · lvh … · screen … ·
   outer … · chin …" — na upload zie je daar bv. "ih 873 · lvh 932 · chin 59px".

HIG/ios-screens skills uit de awesome-skills-map geraadpleegd: tab bar hoort
helemaal onderaan het scherm, niets mag onder de home-indicator — deze fix
doit precies dat (full-bleed balk incl. safe-area).

GETEST (Playwright, iOS-webapp-simulatie viewport 430x873 + screen 430x932):
  --chin = 59px, tabbalk bottom = 932 = schermhoogte ✓
  klassieke standalone 430x932: --chin = 0, onveranderd ✓
Suite: 49 checks — dev én dist 49/49, 0 JS-errors. Nieuw: chin-vuller
aanwezig, --chin gezet, body height >= innerHeight.

Upload: ALLEEN index.html + sw.js naar de repo-root, app op iPhone
VOLLEDIG sluiten (uit het app-overzicht) en opnieuw openen — anders houdt
de oude service worker v71 vast.
