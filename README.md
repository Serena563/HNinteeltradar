# Inteelt Radar · Horse Nation

**Nieuw (2026-12-04za):** tabblad **Wie dekt met wie**: een gok per topmerrie met welke hengst ze gaan dekken, ook met hun eigen hengsten die niet openbaar staan (privé, eigen gebruik). Hengsten op niet beschikbaar tellen niet mee: die hebben geen dekdienst. Per fokker zie je of ze waarschijnlijk omhoog gaan, en of dat alleen lukt met een eigen hengst die je niet op Merrie dekken ziet. Plak daarvoor Merrie dekken met alle hengsten geladen.

**Eerder (2026-12-04z):** de Radar zit ook in de Stalmanager (vanaf versie 2026-12-04c, als `radar.html`), maar alleen zichtbaar nadat je jouw wachtwoord hebt ingevoerd (dubbelklik op het versienummer onderaan). Zonder wachtwoord is er in de Stalmanager niets van te zien, en geeft `radar.html` op GitHub een lege pagina. Daar leest hij je paarden direct, krijgt hij alles wat je bij Plakken plakt, en laat hij nieuws en advies zien op Vandaag, bij het paard en bij de Markt. Op het tabblad Wat nu? staat ook een blok Nieuws: wat er veranderd is sinds de vorige keer.

Een losse web app die laat zien hoe de inteelt in de top van een ras zich ontwikkelt, en wanneer fokkers vastlopen.

## Gebruik
1. **Plakken**: plak de toplijst van een ras (Statistieken → Toplijsten → Per ras, hele pagina kopiëren).
2. Plak de pagina **Merrie dekken** met alle hengsten van een ras (scroll tot "Alle hengsten geladen"). De app leest per hengst of hij openbaar, privé, niet beschikbaar of voor eigen gebruik is.
3. Plak daarna per toppaard de stamboompagina. De app ziet zelf of het een toplijst of een stamboom is.
3. Bekijk de tabbladen:
   - **Wat nu?**: de belangrijkste stappen op een rij: welke merries je nu het beste kunt dekken (en met wie), welke hengsten je dicht houdt, welke merrie het kopen waard is, en welke stambomen nog ontbreken. Met Dropbox verbonden schrijft de Radar dit advies ook naar `inteelt-radar-advies.json`, zodat de Stalmanager (vanaf versie 2026-12-04a) het laat zien bij het paard en bij Fokken.
   - **Toplijst**: inteelt, unieke voorouders en inteeltvrije partners per toppaard.
   - **Combinaties**: inteelt van het veulen voor elke tophengst × topmerrie.
   - **Voorouders**: welke paarden in veel toppaarden terugkomen.
   - **Stallen**: per eigenaar, of ze binnen hun eigen toppaarden nog inteeltvrij kunnen fokken.
   - **Zonder mijn hengsten**: per topmerrie hoeveel inteeltvrije dekhengsten er in het aanbod zijn, en hoeveel daarvan overblijven zonder jouw hengsten. Het aanbod komt uit de Stalmanager (Merrie dekken + je eigen ❤️-hengsten).
   - **SDG-groei**: per topmerrie of er een inteeltvrije hengst is die minstens zo hoog is (kan stijgen), tot 1 punt lager (blijft gelijk), of alleen lager (zakt). Telt het openbare aanbod plus de eigen hengsten van de fokker.
   - **Route naar de top**: voor elk paard van jou de beste partner zonder inteelt (je eigen hengsten plus de openbare hengsten van stallen die je aangevinkt laat), het verwachte veulen-SDG, en hoeveel generaties het nog duurt tot de top 10 en tot de nummer 1. De stijging per generatie wordt gemeten in je eigen gegevens; je kunt hem zelf aanpassen.
   - **Toekomst**: plak de pagina van een paard; de app neemt de lopende dekkingen over (verwachte veulens) en laat zien hoeveel inteelt die veulens krijgen en hoeveel inteeltvrije keus ze later nog hebben.
   - **Wie loopt vast**: per speler of ze vastlopen, krap worden of nog ruimte hebben, en wat er sinds de vorige toplijst veranderd is.

Inteelt wordt berekend over 4 generaties, net als in het spel.

**Inteelt die de top accepteert**: bovenaan Combinaties, Zonder mijn hengsten, Slot-advies, SDG-groei en Wie loopt vast kies je tot hoeveel inteelt de topfokkers een dekking nog bruikbaar vinden (bijvoorbeeld 3,13%). Die tabbladen rekenen dan met die grens. Jouw eigen Route naar de top rekent altijd met 0%.

## Dropbox
De app gebruikt dezelfde Dropbox-app als de Stalmanager. Na *Verbind met Dropbox* haalt hij bij elke start het Stalmanager-bestand op (alleen lezen, hij verandert daar niets aan) en bewaart hij zijn eigen gegevens in `inteelt-radar.json`, zodat je apparaten gelijk blijven. Het adres van deze app moet als Redirect URI in de Dropbox App Console staan.

## Stalmanager
Bij *Plakken* kun je een backup (.json) van de Stalmanager kiezen. Alle ouders die daarin staan worden overgenomen, zodat je minder stambomen los hoeft te plakken.

## Stambomen nodig en Slot-advies
- **Stambomen nodig**: welke stambomen de app nog mist, op volgorde van belang, met een link naar de uitgebreide stamboom.
- **Slot-advies**: per hengst van jou of hij een sleutel is voor de topmerries (een van hun laatste inteeltvrije opties), met een simulator om hengsten open of dicht te zetten.

## Controle
- Paarden met een paardnummer zijn altijd zeker gekoppeld; paarden met ≈ zijn op naam gekoppeld, met een controle op geslacht, ras en SDG.
- Het tabblad **Controle** toont twijfelgevallen (kies het goede paard), stamboom-conflicten (andere vader/moeder uit een nieuwe bron) en dubbele namen (samenvoegen als het hetzelfde paard is).
- Bij elk paard kun je een fout gekoppeld paard wissen en daarna opnieuw plakken.
- Paarden van Horse Nation staan met pensioen: ze tellen mee in stambomen, maar niet als dekhengst.

## Opslag
Alles wordt alleen in de browser bewaard (localStorage). Met *Backup downloaden* en *Backup terugzetten* breng je je gegevens naar een ander apparaat.

## Hosten
Zet `index.html` en `README.md` in een GitHub-repository en zet GitHub Pages aan.
