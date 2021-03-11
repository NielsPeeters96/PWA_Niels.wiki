# Localstorage
De naam localStorage doet precies wat het zegt. Het bewaart gegevens op je eigen, lokale, PC. Als je die gegevens ook wilt benaderen vanaf een andere PC of vanuit een andere browser, moet je de gegevens synchroniseren. Dat kan via een willekeurige server in de cloud (bijv. de host waar je website draait), maar je moet die synchronisatie-actie zelf schrijven.
Wanneer je de website sluit en geen gebruik maakt van LocalStorage raken alle gegevens ook verloren. Denk hierbij aan een applicatie waar je favorieten kunt toevoegen en wanneer je de server opnieuw opstart deze gegevens verdwenen zijn.
Localstorage is synchroon, dus als je grote hoeveelheden gegevens probeert op te slaan, duurt het een stuk langer om deze pagina te laden.

## Voordelen
- Wanneer je een statische website bouwt betekent het gebruik van localstorage dat je webpagina's onafhankelijk van welke webserver uitgevoerd kunnen worden. Er is geen backend taal of logica nodig om gegevens te bewaren omdat de browser die opslaat in de localstorage.
- Naast gegevens bewaren wordt het ook positiever gezien als cookies. Localstorage biedt ten minste 5 MB aan gegevensopslag in alle webbrowsers, waar je in een cookie maar 4kb kunt opslaan.

## Nadelen
- Localstorage kan alleen strings opslaan. Dit maakt het vrij nutteloos om gegevens op te slaan die complexer zijn.
- Het is synchroon, waardoor elke bewerking één voor één uitgevoerd zal worden. Voor complexe applicaties is dit niet heel handig, omdat dit de app vertraagt.
- Elke javascript code op de pagina heeft toegang tot localstorage, waardoor het geen gegevensbescherming heeft. Dit is een vrij grote privacy/veiligheidsreden.

## Wat als localstorage niet werkt?
Kijk welke browser je gebruikt en of deze localstorage ondersteunt. Internet Explorer is een voorbeeld die localstorage niet ondersteunt.

## Hoe kan ik localstorage gebruiken?
Hier een duidelijk filmpje hoe je data kan toevoegen aan je localstorage
[How to use localstorage?](https://www.youtube.com/watch?v=k8yJCeuP6I8&ab_channel=dcode)
