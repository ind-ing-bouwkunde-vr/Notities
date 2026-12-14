# Notities

Een notitie-app voor de Samsung Galaxy Tab (en andere tablets met een pen), in de stijl van Samsung Notes.

**Open de app:** https://ind-ing-bouwkunde-vr.github.io/notities/

## Wat kan je ermee

- Schrijven met de S Pen of typen. Met je vinger scroll en zoom je alleen.
- Elke pagina apart **staand of liggend**, met gelijnde, geruite, gestippelde of blanco achtergrond.
- Pennen: vulpen, balpen, potlood, penseel en kalligrafie. Markeerstift met ronde of vierkante punt.
- Vaste diktes en eigen kleuren in de balk. Via het regenboogbolletje swipe je door kleurpaletten en recente kleuren; het wieltje opent monsters, een spectrum en een pipet.
- Rechte lijnen, en vormen herkennen door de pen even stil te houden: lijn, cirkel, ellips, driehoek, rechthoek, veelhoek, hartje, sterretje, wolkje en bloemetje.
- Mindmaps om te studeren, ook met de pen te tekenen (bol tekenen = vorm, in de vorm schrijven, lijn tussen vormen = verbinding): indeling rond (alle kanten), links en rechts, naar rechts of naar onder, elke hoofdtak een eigen kleur, takken in- en uitklappen om jezelf te overhoren, en alles automatisch netjes verdeeld (Tab = tak, Ctrl+Enter of Enter op een geselecteerde vorm = tak ernaast).
- Gummen: hele lijnen of enkel onder de gum. Houd de penknop ingedrukt om snel te gummen.
- Selecteren door te omcirkelen: verplaatsen, schalen, dupliceren en verwijderen.
- PDF's en afbeeldingen importeren, en exporteren als PDF (heel notitieboek of één pagina).
- Mappen in het overzicht.
- Onderaan twee keer verder scrollen = nieuwe pagina.
- Tekst vet, cursief en onderstreept, per woord.
- **Aanmelden** met je Voilà-account: je notities worden gesynchroniseerd tussen al je toestellen (tablet, laptop, …).

## Installeren op je tablet

1. Open de link hierboven in **Chrome** of **Samsung Internet** op je tablet.
2. Kies in het menu **Toevoegen aan startscherm** (of **App installeren**).
3. Notities staat nu als app op je startscherm en opent schermvullend, ook zonder internet.

## Aanmelden en synchroniseren

Klik in het overzicht rechtsboven op **Aanmelden** en gebruik hetzelfde e-mailadres en wachtwoord als in Voilà.
Doe dat op elk toestel: wat je op je tablet schrijft, verschijnt na een paar seconden ook op je laptop.
Zonder internet werkt alles gewoon verder; zodra je weer online bent, wordt alles gesynchroniseerd.
Het bolletje naast het paginanummer toont de status: groen = gesynchroniseerd, oranje = bezig, rood = probleem.

Notities gebruikt hetzelfde Firebase-project als Voilà (`voila-8504c`). De beveiligingsregels staan in
[`firestore.rules`](firestore.rules): die bevatten de regels van Voilà **plus** een stukje voor Notities.
Na een wijziging plak je ze in de Firebase-console bij **Firestore → Rules** en klik je **Publish**.

## Waar staan je notities?

Alles wordt bewaard **op het toestel zelf**, in de browser. Ben je aangemeld, dan staat er ook een kopie in je eigen, afgeschermde deel van de Firebase-database, zodat je andere toestellen ze krijgen. Je notities komen nooit op GitHub.
Maak af en toe een **back-up** via de knop onderaan het overzicht, en bewaar dat bestand bijvoorbeeld in je OneDrive.
Met **Back-up terugzetten** zet je ze terug, ook op een ander toestel.

> Let op: als je de browsergegevens of de app wist, zijn ook je notities weg. Een back-up voorkomt dat.

## Bestanden

| Bestand | Wat |
|---|---|
| `index.html` | De volledige app |
| `manifest.webmanifest` | Naam, kleur en icoon voor de installatie |
| `sw.js` | Laat de app ook zonder internet openen |
| `firestore.rules` | Beveiligingsregels voor Firebase (samen met Voilà) |
| `icons/` | App-iconen |
