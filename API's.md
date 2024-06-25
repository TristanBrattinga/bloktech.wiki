# API Research

## Web API

Om een leuke web API te vinden ben ik door de lijst van [MDN](https://developer.mozilla.org/en-US/docs/Web/API) gegaan
om te kijken of hier wat interessants en nieuws tussen zat. Ik wilde graag een keer met de **geolocation web API**
werken,
omdat ik hier altijd heel benieuwd naar ben geweest. Ik heb
nog nooit een reden gehad om hiermee te werken dus dit is een kans om hiermee aan de slag te gaan. Deze web API valt
goed te combineren met een data API. Ik zou bijvoorbeeld een data API over steden kunnen koppelen met deze web API.

### Hoe werkt de geoLocation API

Bijna iedere browser ondersteunt de geolocation API, maar het kan ook zijn dat het apparaat waar de gebruiker de website
op bezoekt, de geolocation niet ondersteund of heeft. Om dit te checken schrijf je het volgende stukje client-side JS:

```javascript
if (navigator.geolocation) {
  console.log('Geolocation is supported by this browser.')
} else {
  console.error("Geolocation is not supported by this browser.")
}
```

Wanneer geolocation wordt ondersteund kan je de geografische locatie van gebruiker opvragen met de volgende functie:

```javascript
navigator.geolocation.getCurrentPosition(
  (position) => {
    const latitude  = position.coords.latitude
    const longitude = position.coords.longitude
    console.log(`Latitude: ${latitude}, Longitude: ${longitude}`)
  },
  (error) => {
    console.error(`Error Code = ${error.code} - ${error.message}`)
  }
);
```

Het is ook nog mogelijk om een aantal opties mee te geven aan het ophalen van de locatie.

- Met `enableHighAccuracy` kan je eventueel door middel van GPS een nauwkeurigere locatie ophalen.
- Met `maximumAge` kan je bepalen hoe oud de locatie mag zijn. Een waarde van 30000 betekent dat de API een locatie kan
  teruggeven die max. 30 seconden oud is.
- De `timeout` spreekt redelijk voor zich, maar hiermee geef je aan hoelang het maximaal mag duren om een response van
  de API te krijgen.

```javascript
const options = {
  enableHighAccuracy: true,
  maximumAge:         30000,
  timeout:            27000,
};
```

Met alleen deze stukjes code kan je al de geografische locatie van een gebruiker opvragen. Het is eigenlijk best wel
simpel, maar wel heel handig. Het is uiteraard logisch dat de gebruiker wel JavaScript aan moet hebben staan omdat te
gebruiken, omdat het een web API is.

## Data API

Zoals hierboven beschreven leek het mij een goed idee om de geolocation API te verbinden met een steden API. Zo zou ik
met de opgehaalde coördinaten de dichtstbijzijnde stad op kunnen halen. Vanuit de geolocation API krijg ik een lengte-
en een breedtegraad terug. Het moet dus mogelijk zijn om deze mee te kunnen geven aan de data API. Om te zorgen dat de
gebruiker altijd zijn dichtstbijzijnde stad kan ophalen, vindt de API logica aan de server-side plaats.

### Welke steden data API's zijn er?

Ik ben op het internet gaan zoeken naar verschillende steden API's. Ik heb sommige getest en van sommige alleen de
documentatie gelezen. Een goede github repo waar je een lijst
van [public-apis](https://github.com/public-apis/public-apis?tab=readme-ov-file) kan vinden. De API's die ik heb
onderzocht zijn:

1. [GeoNames API](https://www.geonames.org/export/web-services.html)
2. [GeoDB Cities API](http://geodb-cities-api.wirefreethought.com/demo)
3. [Country State City API](https://countrystatecity.in/)
4. [API Ninjas](https://api-ninjas.com/)

Omdat ik vanuit de geolocation API een lengte- en breedtegraad terug krijg, moet ik opzoek gaan naar een API die reverse
geocoding heeft. Dit houdt in van coördinaten naar plaats en normale geocoding is van plaats naar coördinaten.

#### GeoNames API
Ik heb deze API gevonden op het internet, maar de website zag eruit alsof het uit 2010 kwam en ik begreep er niks van. 
Er is wel een mogelijkheid om steden hiermee op te halen, maar ik ben gelijk verder gaan kijken naar een andere optie. 

<img width="694" alt="geonames" src="https://github.com/TristanBrattinga/bloktech/assets/96078643/a38d392b-2033-42f8-9f1b-f30fb348548f">

#### GeoDB Cities API

Deze API was opzich wel duidelijk qua documentatie, maar er moesten teveel params meegegeven worden en de demo werkte
niet echt. Dit was voor mij genoeg reden om verder te kijken naar iets beters.

<img width="1152" alt="geodb" src="https://github.com/TristanBrattinga/bloktech/assets/96078643/e618f06c-7b01-455c-b4ed-300cc393a9b2">

#### Country State City API

Met `Country State City API` kan je eigenlijk alleen maar zoeken naar steden in landen of steden in staten. In mijn
geval is dit dus niet handig, omdat ik opzoek ben neer het ophalen van huidige stad waar de gebruiker zich in bevindt.
De API heeft wel een hele duidelijke documentatie en ziet er zeker gebruiksvriendelijk uit.

<img width="296" alt="countrystatecity" src="https://github.com/TristanBrattinga/bloktech/assets/96078643/24c19845-7113-41a9-ad67-9e6e8726182e">
<img width="296" alt="countrystatecity" src="https://github.com/TristanBrattinga/bloktech/assets/96078643/319ddb87-47b2-4be6-9619-35479549bb53">


#### API Ninjas

De API library van API Ninjas is extreem uitgebreid. Zij hebben 81 verschillende API's waar je 10000 gratis API calls
kan maken in een maand. Of je moet dit voor commercieel gebruik inzetten, maar anders kom je hier nooit aan. Zij hebben
een API voor reverse geocoding en gewone geocoding.



### API Ninjas

Ik heb uiteindelijk gekozen voor de API van API Ninjas, omdat deze library heel uitgebreid is en het gebruik heel
makkelijk. Ze hebben bij iedere API een demo die je gelijk kan testen en de documentatie is heel duidelijk. De keuze was
snel gemaakt na het vergelijken van de bovenstaande API's. API Ninjas heeft de reverse en gewone geocoding API.

![api-dir](https://github.com/TristanBrattinga/bloktech/assets/96078643/5fb1d1ce-96ab-416c-b3bc-62183ddce84c)

Ik moest uiteraard wel een API-key aanvragen. Dit heb ik gedaan door simpel een account te creëren en een API-key aan te
vragen. Deze krijg je gelijk te zien op de website en hoef je geen mail voor te krijgen. Super handig! Hieronder is te
zien hoe de API werkt. Je bent verplicht een lengte- en breedtegraad mee te geven en dan krijg je de dichtstbijzijnde
stad terug als response.

![api-reverse](https://github.com/TristanBrattinga/bloktech/assets/96078643/d3716413-c0d2-45d2-836d-c0569ad08a42)

Hieronder staat ook nog een code voorbeeld die uitlegt hoe je de API voor verschillende programmeertalen kan gebruiken.

<img width="691" alt="api-poss" src="https://github.com/TristanBrattinga/bloktech/assets/96078643/b339fd6a-e2a7-4534-84f5-df15e66e2ef0">

### Hoe gebruik ik de API

Vanuit mijn client-side JavaScript stuur ik een request naar de server waarbij ik de verkregen lengte- en breedtegraad
meegeef in de body. Dit doe ik via een `POST` request naar de `/location` route. In mijn `server.js` heb ik mijn POST
route function opgezet. Deze is hieronder te zien.

Ik haal vanuit de request body de meegestuurde lengte- en breedtegraad op en geef deze mee aan de API url. Met
templating vul ik deze in, in de url-string.

Hierna heb ik een `try/catch` blok opgesteld om potentiële errors op te vangen bij het ontvangen van een foute response.
In het `try` gedeelte stel ik fetch functie op d.m.v. de fetch API. Hier pass ik de url met de ingevulde lengte- en
breedtegraad aan mee. Het fetchen naar de API is een `GET` request en als headers stuur ik de API-key mee die ik ophaal
uit mijn `.env` bestand.

Dan definiëer ik de constante `cityData` en daar wacht ik tot ik de response van de API-call terug heb. Als dit
afgehandeld is, geef ik een status code van `200` mee en stuur ik de cityData terug naar de client-side van de
website. Als er geen JavaScript aanwezig is, kan ik de cityData niet meesturen naar de client-side, want die is niet
actief. In dit geval moet ik in de server een EJS-template renderen op de `/location` route, waar ik dan de cityData
aan meegeef.

Wanneer het fetchen niet succesvol verloopt en er een error ontstaat, komt de code terecht in het `catch` blok. Hierbij
geef ik een status code van `500`, wat betekent Internal Server Error, en een klein beetje JSON met wat extra uitleg.

```javascript
app.post('/location', async (req, res) => {
  const { latitude, longitude } = req.body
  const url                     = `https://api.api-ninjas.com/v1/reversegeocoding?lat=${latitude}&lon=${longitude}`

  try {
    const response = await fetch(url, {
      method:  'GET',
      headers: {
        'X-Api-Key': process.env.NINJA_API_KEY,
      },
    })

    const cityData = await response.json()

    if (req.get('X-Requested-With') === 'XMLHttpRequest') {
      // Client-side JavaScript expects JSON
      res.status(200).json({
        status: 'success',
        cityData
      })
    } else if (req.accepts('text/html')) {
      // Form submission expects HTML
      res.render('location', {
        cityData,
      })
    }
  } catch (error) {
    res.status(500).json({
      status:  'error',
      message: 'Failed to retrieve city data',
      error:   error.message,
    })
  }
})
```