# Week 4

## Zoekfunctie 
Deze week heb ik een werkende zoekfunctie gemaakt en een resultaten pagina.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/2fc1e980-8f46-4fce-a5a9-f19a1ac50b45)

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/d1b3fab6-663c-42fe-b955-8ecbfb58a613)

Deze functie handelt inkomende GET verzoeken af op de route /search/. Het haalt de zoekopdracht (query) op uit een parameter van het verzoek. Vervolgens roept het de getMovieDBData functie aan om zoekresultaten op te halen van tmdbmovies op basis van de gegevens zoekopdracht.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/f633e0b2-fe0d-4b14-b24f-b522933c9e35)

Deze functie handelt de Post verzoeken af. Wanneer het een POST ontvangt, wordt het verzoek doorgestuurd naar de /search/-route door een HTTP-redirect. Het doorsturen omvat ook de queryparamater 'q', die wordt uit het POST verzoek gehaald (de ingevoerde zoekopdracht). Hierdoor wordt de gebruiker naar de zoekresultatenpagina geleid op basis van de ingevoerde zoekopdracht.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/8d39c058-f5e9-4b3a-bda0-80ec116a3d19)

## Styling
Deze week begon ik nog wat extra aandacht aan de styling te geven. Ik had mijn hoofdpagina al gestyled met wat flexboxes en een side scroll carrousel.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/110db162-e8d5-45fb-bb23-528007c5b36f)

Hier heb ik ook gebruik gemaakt van nesting, omdat ik dat zelf leesbaarder vind.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/6141408e-0d3e-4793-9d2f-1e9f847c163d)

Voor de collectie pagina heb ik een grid gebruikt omdat ik daar eigenlijk te weinig mee werk en het weer een wil gebruiken.

## Wat zou ik nog willen toevoegen
Als ik hier langer aan zou mogen doorwerken en mijn server niet steeds crashte had ik nog een paar extra functionaliteiten willen toevoegen.
- Een mijn favorieten lijst functie met cookies.
- Nieuw ontwerp qua styling want nu is het nog erg basic.
- Login pagina
- Transitie API 

## Reflectie
Aan heb begin vond ik dit de meest intimiderende opdracht tot nu toe (met browser tech), aangezien er veel javascript terugkwam en omdat ik niks wist van server side rendering. Uiteindelijk was de opdracht nog best te doen en vond ik het gemakkelijker gaan dan ik dacht, alleen de server die steeds crashte vond ik ontzettend irritant.

### wat heb ik geleerd
In de voorgaande vakken kreeg ik vaak als feedback mee dat ik te weinig vragen stel, waardoor ik niet vooruit kwam. Ik denk dat ik tijdens dit vak hier verandering aan heb gebracht en dat ik erg veel vragen heb gesteld om vooruit proberen te komen. Het hele concept server side rendering, werken in de commandline, localhost, .env, node.js, tinyhttps en liquid heb ik allemaal geleerd. Ik weet nu hoe ik data kan ophalen vanuit een API en hoe ik het kan tonen op mijn webpagina, ook kan ik nu een zoekfunctie schrijven

### Waar had ik moeite mee
Ik heb nog steeds moeite met de logica in javascript want ik vind het gewoon moeilijk om allemaal te begrijpen en om zelf javascript code te bedenken. Ook vond ik het lastig om out of the box te denken en creatief te zijn omdat ik zo geïntimideerd was van de opdracht. Ik dacht dat het beter zou zijn om mijn creativiteit achterwege te laten en mijzelf iets meer te focussen op de functionaliteiten en API's. 
