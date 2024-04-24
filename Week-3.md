# Week 3

## CSS/JS server crash
In week 2 begon ik al met stijlen alleen bleek het elke keer dat wanneer ik iets in mijn CSS opsloeg mijn server crashte. Ik ben bij Declan en Cyd geweest maar beide lukte het niet om dit probleem op te lossen. Hierdoor werd mijn workflow erg irritant omdat ik na elke wijziging de server moest killen en moest herstarten. Declane stelde nog voor dat ik alles om moest bouwen naar express maar hier had ik al geen tijd meer voor. Om het allemaal nog leuker te maken bleek dat ook bij elke JS wijziging mijn server crashte. Om het nog leuker te maken wanneer ik thuis werk krijg ik een 500 server error omdat mijn fetch telkens faalt.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/3a549ee1-de38-41e5-aec7-20f754be8502)

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/11f26c93-b6f1-4e48-b722-3c784670c238)

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/b67ba60c-a402-4b5f-86fe-f5e28e6c69d3)


## Detailpagina
Voor iedere film/serie wilde ik een detailpagina maken. Wanneer je op een film/serie klikt wordt je naar de detailpagina van die film/serie geleid.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/4eb80e6c-27c6-4d0f-bee1-962757fec4fb)

Deze functie handelt de GET verzoeken af op de route /movie/:id/. Het haalt het film-ID op uit de URL. Daarna roept het de getMovieDBData functie aan om gedetailleerde informatie over de geselecteerde film op te halen van de tmdb API met behulp van het film-ID.  

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/9c33f035-015a-4241-82c5-ee3ce830e5df)

Wanneer je nu op een film/serie klikt wordt je naar de detailpagina van de desbetreffende film/serie gestuurd.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/e3de0925-f685-4d37-a720-dc087c9a4add)

## Trending & top rated
Naast trending movies heb ik ook upcoming en top rated movies/series toegevoegd.

![image](https://github.com/JustinPrins98/API-2324/assets/118190801/3c316e01-d879-4914-bce3-23fa3a55cb45)



## Wat wil ik volgende week doen
- Werkende zoekfunctie 
- Styling
- Documentatie.