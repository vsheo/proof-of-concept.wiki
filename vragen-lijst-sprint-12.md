## Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten

Client-side JavaScript gebeurt in de browser van de gebruiker. Dit kan gebruikt worden om bijvoorbeeld CSS aan te passen of HTML elementen attributen toe te voegen of weg te halen.
het kan ook gebruikt worden voor een client-side fetch met prevent default, waar je handmatig de nieuwe data ophallt en op de pagina inlaad waar het nodig is. zodat je je pagina niet hoeft te refreshen

[CSS voorbeeld:](https://github.com/vsheo/proof-of-concept/blob/e26190845297bdb90bbcfb7bb06568ecbd238a2c/public/main.js#L125-L139)
hier selecteer ik een kleur die met inline css op het element was geplaatst en plaats het in een nieuw custom property. die ik in CSS verder gebruikt
in mijn readme leg ik [hier](https://github.com/vsheo/proof-of-concept/blob/main/README.md#evolution-hover---color) uit waarom ik dat doe

[HTML voorbeeld](https://github.com/vsheo/proof-of-concept/blob/e26190845297bdb90bbcfb7bb06568ecbd238a2c/public/main.js#L102-L108)
hier sluit ik een details element als de gebruiker op het laatste element in de details element tab klikt


Server-side JavaScript wordt gebruikt om de server op te zetten, zoals het maken van routes voor elke webpagina, het ophalen van data uit de database en het meegeven van data aan een route/webpagina.
maar ook voor data van webpaginas ophalen verwerken in de server en dan die data meesturen naar dezelfde route
je kan ook server side functies schrijven om herhalende code te voorkomen

[route voorbeeld](https://github.com/vsheo/proof-of-concept/blob/5ca54ce7826235182fc3bddd1fa297752e271ed0/server.js#L48-L63)
[search request verwerken voorbeeld](https://github.com/vsheo/proof-of-concept/blob/5ca54ce7826235182fc3bddd1fa297752e271ed0/server.js#L124-L135)
[functies voorbeeld](https://github.com/vsheo/proof-of-concept/blob/5ca54ce7826235182fc3bddd1fa297752e271ed0/server.js#L292-L303)






## Ik heb een strategie voor server-side JavaScript debuggen, voor client-side JavaScript debuggen, en voor Liquid code debuggen
Client-side debuggen: hiervoor gebruik ik altijd console.log op verschillende plekken om te zien wat er gebeurt.

Voor server-side gebruik ik eerst {{ data | json }} om te controleren of de data op de webpagina terechtkomt.
Daarna gebruik ik in server.js console.log. Op de website trigger ik deze console.log door op knoppen of links te klikken en daarna kijk ik wat de console.log teruggeeft in de vscode terminal.

Als liquid niet verkt dan neem ik een voorbeeld uit de documentatie die lijkt op wat ik nodig heb, bijvoorbeeld een for loop, if/else of assign. en dan voeg ik mijn data daarin toe





## Ik kan GET en POST routes aanmaken en request parameters gebruiken 
Ik kan GET en POST routes maken en ik kan data via een link of een form doorsturen naar de server. Met request.params kan ik de data ophalen en gebruiken, Bijvoorbeeld om een POST of een search te doen om specifieke data op te halen

[index get voorbeeld](https://github.com/vsheo/proof-of-concept/blob/main/README.md#routes---index-get)
[index post voorbeeld](https://github.com/vsheo/proof-of-concept/blob/main/README.md#routes---index-post)
[search voorbeeld](https://github.com/vsheo/proof-of-concept/blob/main/README.md#routes---search)





## Ik kan server-side JSON data fetchen uit een REST API
ik kan data ophalen met fetch en verwerken in server

[detail pagina data ophalen](https://github.com/vsheo/proof-of-concept/blob/main/README.md#routes---detail)





## Ik kan data uit een REST API filteren of sorteren
Ik weet hoe ik een fetch URL kan schrijven met parameters, zodat ik alleen de data ophaal die ik nodig heb en zo minder onnodige data binnenhaal in met een fetch.
ik kan op de server ook verder filteren met `map()` en `filter()`

[map voorbeeld](https://github.com/vsheo/proof-of-concept/blob/5ca54ce7826235182fc3bddd1fa297752e271ed0/server.js#L299)
[filter voorbeeld](https://github.com/vsheo/proof-of-concept/blob/5ca54ce7826235182fc3bddd1fa297752e271ed0/server.js#L130-L132)





## Ik snap wat het async keyword doet in JavaScript code
async betekent dat je await kunt gebruiken om te wachten totdat bijvoorbeeld een fetch helemaal klaar is, en daarna verder kunt gaan met de volgende regel code.





## Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON
ik weet wat try/catch is, en ik gebruik het om errors bij het parsen van JSON, verkeerde invoer vanuit de pagina op te vangen
dit gebruik ik samen met de ingebouwde error handler van express om een error pagina te tonen

[voorbeeld](https://github.com/vsheo/proof-of-concept/blob/5ca54ce7826235182fc3bddd1fa297752e271ed0/server.js#L76-L105)





## Ik kan met een client-side fetch een werkend formulier verrijken
ik kan flient side fetch uitvoeren, de default behavior van de browser stoppen. uit de data van de fetch alleen ophalen wat ik nodig het/ wat ik wil updaten op mn pagina. dat in laden zoder dat de pagina refreshed

[client side fetch voorbeeld](https://github.com/vsheo/proof-of-concept/blob/main/README.md#client-side-fetch---search)





## Ik kan multi-page en single-page view transitions inzetten en aanpassen
- Ik heb de multipage view transition toegepast
- Single page page view transitions kan ik nu ook toepassen, [voorbeeld](https://github.com/vsheo/proof-of-concept/blob/main/README.md#view-transition)





## Ik kan verschillende manieren van responsive images uitleggen en toepassen
- Met het picture element kan ik meerdere image formats aanbieden. Als de browser de eertse niet ondersteunt dan neemt het de volgende source in de picture element.





## Ik weet hoe ik de resultaten van een performance audit moet interpreteren en hoe ik performance problemen kan oplossen
Serve images in next-gen formats: Dit heb ik opgelost door mijn afbeeldingen om te zetten naar moderne formaten zoals AVIF of WebP, die betere compressie bieden en sneller laden dan traditionele formaten zoals JPEG of PNG.

Image elements do not have explicit height and width: Dit heb ik opgelost door inline height en width toe te voegen aan de img elementen, zodat de browser de ruimte voor de afbeeldingen kan reserveren voordat ze geladen worden. Ook gebruik ik Directus om afbeeldingen op te vragen met specifieke heights en widths, zodat de afbeeldingen de juiste afmetingen hebben.

Daarnaast voorkom ik hiermee grote layout shifts, omdat de ruimte voor de afbeelding al is gereserveerd voordat de afbeelding geladen wordt

De andere resultaten heb ik onderzocht en gedocumenteerd in [deze wiki](https://github.com/vsheo/performance-audit/wiki/Performance-Audit). Ik heb ze nog niet toegepast in mijn eigen website





## Ik weet hoe ik met client-side JS de UX kan verbeteren, rekening houdend met progressive enhancement
Ik weet dat ik hier eerst goede HTML moet schrijven, zodat de functie kan werken zonder CSS en JS, en daarna het mooier maken met CSS en enhancements toepassen met JS

[voorbeeld](https://github.com/vsheo/proof-of-concept/blob/5ca54ce7826235182fc3bddd1fa297752e271ed0/public/main.js#L106-L108)
hier heb ik ervoor gezorgd dat het details element vanzelf sluit als je eruit wilt gaan met tab.





## Ik weet hoe ik binnen HTML, CSS en client-side JS nieuwe technieken toe kan passen, rekening houdend met oudere browsers
Ik weet nu ongeveer welke HTML en CSS op de 3 grote browsers ondersteund wordt.(chrome, firefox en safari)
als ik iets nieuws gebruik of iets die ik niet vaak gebruik kijk ik eerst op `can i use` hoe goed het ondersteund wordt
Voor CSS is er de @support, als de browser het niet ondersteunt, wordt dat stukje code overgeslagen.
In [JavaScript](https://github.com/vsheo/proof-of-concept/blob/5ca54ce7826235182fc3bddd1fa297752e271ed0/public/main.js#L65-L73) gebruik ik if statements, als de browser het niet ondersteunt, wordt dat overgeslagen





## Ik weet wat objecten, arrays, strings, loops, variabelen, functies en parameters zijn, en kan die in JavaScript inzetten
- Objecten: dit is een variabele in JavaScript waarin je data kunt opslaan die lijkt op JSON
- Arrays: een array is een lijst in JavaScript. Alles tussen de rechte haakjes [] is een array
- Strings: een string is een variabele die alleen tekst bevat. ook als het cijfers heeft wordt het als tekst gereken, met deze cijfers kan je niet rekenen
- Loops: is een manier om een stuk code meerdere keren te herhalen. JavaScript heeft verschillende manieren om te loopen. ik gebruik forEach het meest. Er zijn ook while loops, deze blijven doorgaan zolang iets True is, moet zelf aangeven wanneer het False is.
- Variabelen: een variabele is iets waarin je data kunt opslaan. De data kan een getal, string of array zijn. Een variabele maak je aan met let, const of var
- Functies: functies zijn een manier om code makkelijk te hergebruiken. Als je de functie ergens anders weer nodig hebt, hoef je alleen de naam van de functie aan te roepen
- parameters: dit zijn variablen die je maakt wanneer je de functie maakt(op de eerste regel). wanneer je de functie aanroept dan moet je iets hier doorgeven, anders werkt de functie niet





## Ik weet wat geavanceerdere concepten in JavaScript zijn, zoals closures, promises, callbacks, scope en de event loop
Promises is een onderdeel van async functies en zorgt ervoor dat je code wacht totdat de vorige regel code klaar is, voordat het verder gaat.
De rest van deze concepten ken ik nog niet.





## Ik kan via GitHub met feature branches werken, pull requests aanmaken, reviewen en mergen
ik weet wat feature branches zijn en waarvoor ik ze kan gebruiken. ik kan pull request aanmaken, andere pull request reviewen. pull request mergen en ook merge conflicten oplossen





## Ik weet hoe ik formulieren pro-actief kan valideren met client-side code
Ik weet dat de browser meldingen kan geven als iets succesvol is toegevoegd aan een lijst, of juist niet. Ik heb dit nog niet toegepast op mijn website.





## Ik weet de eerste regel van ARIA, en wat dat betekent voor hoe ik HTML schrijf
De eerste regel van ARIA is: schrijf goede semantische HTML, zodat je zo min mogelijk of helemaal geen ARIA-labels nodig hebt





## Ik weet wat layout shifts zijn, door wat ze veroorzaakt worden, hoe ik ze kan meten en hoe ik ze kan oplossen
layout shift is iets dat gebeurt wanneer je layout veranderd wanneer je pagina al geladen is.
bijvoorbeeld wanneer een afbeelding later op beeld komt, waardoor de layout plotseling veranderd.
dit kan je voorkomen door height en width op het element te plaatsen zodat de browser plaats kan reserveren voor de elementen.





## Ik weet wat de Core Web Vitals zijn, hoe ik die kan meten, en hoe ik de cijfers moet interpreteren
- Core Web Vitals is iets dat Google heeft bedacht om de performance van websites te meten
- Om snel een beeld te krijgen van jouw website performance kun je een Lighthouse test doen. Als je meer details wilt weten, kun je een WebPageTest doen, en als je data wilt van hoe de website voor meerdere gebruikers werkt, kun je een PageSpeed test doen
- Door de test te doen, kun je met de kleuren al zien of iets verbeterd moet worden. Groen is "passed", rood is "failed" en grijs is iets dat niet getest kon worden





## Ik weet hoe perceived performance invloed heeft op de beleving van een gebruiker, en ik heb de ontwerp- en code vaardigheden om die toe te passen
Perceived performance kan je website sneller laten voelen dan het is, door bijvoorbeeld een loader te tonen wanneer iets bezig is met laden.





### Ik kan UI states in meerdere lagen van progressive enhancement inzetten om de UX te verbeteren
Dit betekent dat ik met HTML alleen al een UI state heb die de gebruiker feedback geeft op zijn interacties met de website, en daarna verbeteringen maak met CSS en JavaScript.

### Ik kan een UI leuker en prettiger maken, zonder de core functionaliteit uit het oog te verliezen
ik ben hiermee bezeig te oefenen bij de deeltaak progressive enhancement


### Ik kan scroll-driven animations inzetten om de UI beter te maken
Ik heb een scroll driven animatie gemaakt voor de header. Bij een scroll naar beneden gaat de header uit het scherm, en bij een scroll naar boven komt deze terug. Hierdoor is er meer ruimte op het scherm voor de content. Als de gebruiker de header weer nodig heeft, komt deze makkelijk terug. Voor mobiel is dit heel handig, omdat het scherm klein is, en als de gebruiker ver onderaan is, hoeft hij niet helemaal naar boven te scrollen om de header terug te vinden.
[scroll event listener](https://github.com/vsheo/user-experience-enhanced-website/blob/a1b0d7dbfbdfc945333f1781c0299ab4fc535cef/public/scripts/main.js#L108-L129)


### Ik weet hoe ik verschillende vormen van feature detection in kan zetten in HTML, in CSS en in client-side JS
- In HTML hoef ik niks extra's te doen, omdat de browser de code overslaat als hij het niet herkent
- In CSS kun je gebruik maken van @supports, de code hier binnen werkt dan alleen als de browser het herkent
- In JavaScript kun je if statements gebruiken om te controleren of de browser het herkent, dit wordt ook overgeslagen als de browser het niet herkent