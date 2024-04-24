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

## Wat zou ik nog willen toevoegen

## Reflectie

### wat heb ik geleerd

### Waar had ik moeite mee
