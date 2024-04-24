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
Ik begreep eerst niet hoe ik images in moest laden. Daarom vroeg ik hulp bij de docenten. Ik maakte dus een fout en probeerde afbeelding uit mijn eigen mapjes in te laden, maar ik moest natuurlijk afbeeldingen vanuit TMDBmovies inladen. Daarom heb ik een pad in mijn liquid bestand gemaakt die de foto's inlaad.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/103af0f6-bd10-44de-b5da-06617cefd3b9)

### .env
Mijn docent heeft mij uitgelegd wat een .env is. Hierdoor is mijn API-Key niet voor iedereen zichtbaar en kunnen ze bijvoorbeeld niet met mijn API-KEY een DDOS aanval uitvoeren.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/3e2b01e5-fd1b-49a1-bba6-996e739e7c75)

## Stijlen
Het was tijd om al een beetje te gaan stijlen aangezien ik op dit moment de meeste functionaliteiten al redelijk in mijn website heb verwerkt. Deze functionaliteiten zijn de Trending, upcoming movies.

Ik heb een horizontal scroll gemaakt voor trending movies en de header gestyled.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/54c3518c-1486-46b2-83fc-b578bd9c388f)


## Wat wil ik volgende week doen?
In week 3 wil ik de volgende dingen toepassen.
- Werkende zoekfunctie
- Collection van alle films
- Detailpagina's