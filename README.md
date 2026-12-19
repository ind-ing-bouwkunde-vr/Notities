# Notities

Een notitie-app voor de Samsung Galaxy Tab (en andere tablets met een pen), in de stijl van Samsung Notes.

**Open de app:** https://ind-ing-bouwkunde-vr.github.io/notities/

## Wat kan je ermee

- Schrijven met de S Pen of typen. Met je vinger scroll en zoom je alleen.
- Elke pagina apart **staand of liggend**, met gelijnde, geruite, gestippelde of blanco achtergrond.
- Pennen: vulpen (gladde lijn die met druk en snelheid dikker en dunner wordt), balpen, potlood, penseel en kalligrafie. Markeerstift met ronde of vierkante punt (met afgeronde hoeken).
- Penpaneel (tik nog eens op de pen of markeerstift): soort pen, grootte, dekking, "Lijnen recht maken" apart per pen, 40 kleuren en favoriete pennen.
- Vaste diktes en eigen kleuren in de balk. Via het regenboogbolletje swipe je door kleurpaletten en recente kleuren; het wieltje opent monsters, een spectrum en een pipet.
- Rechte lijnen, en vormen herkennen door de pen even stil te houden: lijn, boog, gebogen lijn, cirkel, ellips, driehoek, rechthoek, veelhoek, hartje, sterretje, wolk (kader) en bloemetje.
- Vormen en kaders: rechthoek, afgeronde rechthoek, ovaal, wolk (echt kader: bolletjes blijven even groot), driehoek, ruit, ster, hart, lijn en pijl; met of zonder vulling, doorlopend, streepjes of stippels.
- Mindmap: tik voor de titel, + voegt takken toe die zich netjes rond verdelen. De vakjes blijven leeg om met de pen in te schrijven (of kies Typen). Kleurenpaletten: de titel in de hoofdkleur, elke tak een eigen kleur, deeltakken in een lichtere tint van hun tak.
- Mindmap-modus met een extra werkbalk: schrijven of typen, kleurenpalet (ook eigen paletten maken), de pen om in de vakjes te schrijven, vorm, indeling, lijnen, hulplijnen in het vakje waarin je schrijft, een niveau nummeren (1, 2, 3 in een bolletje) en een kleur per tak. Vakjes kunnen een uitleg (lagere tekst met puntjes) krijgen die je kan verbergen om jezelf te overhoren. Vakjes versleep je met je vinger en maak je groter of kleiner met het hoekje rechtsonder.
- Paginaformaten: A4, A4 met extra ruimte rechts of onder (handig naast een PDF), A3 en grote vellen (A2, A1) voor grote mindmaps.
- Overzicht met favorieten (ster) en recent geopende notitieboeken.
- Mindmap: een tak omzetten naar een opsomming op een nieuwe pagina (Naar tekst); kaderkleur als penkleur.
- Sjablonen: Cornell, weekplanning, oefenblad en takenlijst.
- Kopiëren, knippen en plakken met de lasso, ook naar een ander notitieboek (tik met de lasso op een lege plek).
- Gummen: hele lijnen of enkel onder de gum. Houd de penknop ingedrukt om snel te gummen.
- Selecteren door te omcirkelen (wat de lasso raakt, telt mee): verplaatsen, schalen, dupliceren en verwijderen.
- PDF's en afbeeldingen importeren, en exporteren als PDF (heel notitieboek of één pagina).
- Overzicht zoals Samsung Notes: mappen met gekleurd tabje, mappen in mappen met kruimelpad, zoeken (ook in getypte tekst), sorteren op datum gemaakt, gewijzigd of naam, grote of kleine miniaturen of lijst, en Bewerk om meerdere items tegelijk te verplaatsen of te verwijderen.
- Onderaan twee keer verder scrollen = nieuwe pagina.
- Paginaoverzicht: zijbalk met miniaturen om te springen, pagina's te verslepen, te dupliceren of te verwijderen.
- Prullenbak: verwijderde notitieboeken blijven 30 dagen bewaard (via ⋯ in het overzicht).
- Herinnering om een back-up te maken als je laatste back-up meer dan een week oud is.
- Tekst vet, cursief en onderstreept, per woord.

## Installeren op je tablet

1. Open de link hierboven in **Chrome** of **Samsung Internet** op je tablet.
2. Kies in het menu **Toevoegen aan startscherm** (of **App installeren**).
3. Notities staat nu als app op je startscherm en opent schermvullend, ook zonder internet.

## Waar staan je notities?

Alles wordt bewaard **op het toestel zelf**, in de browser. Je notities gaan niet naar GitHub of naar een server.
Maak af en toe een **back-up** via de knop onderaan het overzicht, en bewaar dat bestand bijvoorbeeld in je OneDrive.
Met **Back-up terugzetten** zet je ze terug, ook op een ander toestel.

> Let op: als je de browsergegevens of de app wist, zijn ook je notities weg. Een back-up voorkomt dat.

## Bestanden

| Bestand | Wat |
|---|---|
| `index.html` | De volledige app |
| `manifest.webmanifest` | Naam, kleur en icoon voor de installatie |
| `sw.js` | Laat de app ook zonder internet openen |
| `icons/` | App-iconen |

## Technisch tekenen
- **Aanduiding** (vormen): sleep van een punt naar waar de tekst moet komen en typ; de lijn met bolletje volgt het tekstvak.
- **Arceringen**: grond, beton, zand, mortel, hout, isolatie, metselwerk, staal als vulling van een vorm.
- **Eigen vorm (veelhoek)**: tik de hoekpunten aan (of sleep een zijde), tik op het eerste punt om te sluiten; vulling en arcering mogelijk.
- **Gebroken lijn**: sleep stuk per stuk, telkens vanaf het laatste punt; tik op het laatste punt om te stoppen. Knikken scherp of afgerond.
- **Vastklikken** aan randen en middens van andere vormen (en op ruitjes-/puntjespagina's aan het raster); aan/uit in het vormenmenu.
- **⋯ in de selectiebalk**: naar voren/achter, maten intikken in mm, groeperen, als symbool bewaren. Symbolen staan in het vormenmenu (Mijn symbolen) in alle notitieboeken.

## Handschrift naar tekst
Selecteer handschrift met de lasso, of een mindmapvak met handschrift, en tik op **Naar tekst**. De app gebruikt eerst de handschriftherkenning van de browser zelf (op het toestel); is die er niet, dan vraagt ze één keer toestemming om de online herkenning van Google te gebruiken (uit te zetten via ⋯ → Lettertype voor getypte tekst). In een mindmapvak wordt de titel en de uitleg apart omgezet. Ongedaan maken kan.

## Lettertype
Via ⋯ → Lettertype voor getypte tekst kies je hoe getypte tekst eruitziet: Handschrift (Kalam), Gewoon (Figtree), Open Sans, Lato, Roboto, Klassiek, Typemachine, of een eigen lettertypebestand (.otf, .ttf, .woff) dat in de browser bewaard wordt.
Open Sans, Lato en Roboto (SIL Open Font License 1.1, via Fontsource) zijn ingebouwd zodat ze ook offline werken.

Getypte tekst gebruikt het handschriftlettertype Kalam (Indian Type Foundry, SIL Open Font License 1.1), ingebouwd in de app zodat het ook offline werkt.
