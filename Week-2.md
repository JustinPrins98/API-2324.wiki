# Week 2

## Wat heb ik gedaan
Deze week begon ik met het gebruiken van Liquid en tinyhttps. Ik wilde meteen gaan starten met data inladen vanuit een API, alleen liep ik al snel overal tegen aan omdat ik niks begreep. Vervolgens kreeg ik van Declan de tips om de documentatie van tinyhttps en Liquid te lezen, dit heb ik dan ook gedaan. Vervolgens heb ik ook een mini samenvatting in mijn wiki geschreven over Liquid en tinyhttps. Ik begreep niet veel van de documenatie maar toch heeft het me een klein beetje geholpen om ten minste de basis wat duidelijker te maken.

### Data inladen
Vervolgens is het me gelukt om een API van TMDBmovies in te laden. Door mij goed in te lezen op de site van TMDBMovies bleek het eignelijk best makkelijk om de API te verbinden, nu moest ik het alleen nog visueel maken. 

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/9b70d747-f912-4e11-b9f5-483eedcecedc)

De code probeert een GET verzoek af te handelen op een route. Dit is een asynchrone functie en haalt gegevens op van themoviedb.org. De gegevens worden opgehaald en gestuurd naar mijn server.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/e2c66175-91cb-4f73-ac41-271e151506b5)

De functie 'getMovieDBData' is een asynchrone functie die gegevens van de tmdb movie API ophaalt door een opgegeven URL te gebruiken. Het voegt een API KEY toe aan de URL door een ENV te gebruiken. Het maakt gebruik van de de fetch API om een GET verzoek naar de URL te doen. De response wordt omgezet naar JSON en weergeven als resultaat.


![image](https://github.com/JustinPrins98/API-2324/assets/118190801/af47a465-be97-49fb-9617-eef11c1867e7)


### Header
Ik begreep eerst niet hoe ik de jpeg's in moest laden. Daarom vroeg ik hulp bij de docenten. Ik maakte dus een fout en probeerde afbeelding uit mijn eigen mapjes in te laden, maar ik moest natuurlijk afbeeldingen vanuit TMDBmovies inladen.
[Afbeelding Liduid.js]

### Detailpagina
Ik had wat vragen over het maken van een detailpagina ik wist namelijk nog niet precies hoe ik de data van een bepaalde id moest oproepen om daar vervolgens een detailpagina van te maken. Daarom vroeg ik de docent om hulp. De docent heeft vervolgens mijn server.js wat opgeschoond en overzichtelijker gemaakt. Vervolgens heeft ze uitgelegd wat een .env is en waar dat goed voor is.
[Afbeelding server.js opgeschoond]

### .env
Ik had wat
[Afbeelding .env] 

## Stijlen
Het was tijd om al een beetje te gaan stijlen aangezien ik op dit moment de meeste functionaliteiten al redelijk in mijn website heb verwerkt. Deze functionaliteiten zijn de Trending, upcoming movies en de detailpagina's.

Ik heb een horizontal scroll gemaakt voor trending movies en de header gestyled. Aan het stijlen van de detailpagina's moet ik nog beginnen.
[Afbeelding homepage]
[Afbeelding detailpagina]

## Wat wil ik volgende week doen?
In week 3 wil ik de volgende dingen toepassen.
- Werkende zoekfunctie
- Collection van alle films
- Styling van de detailpagina's