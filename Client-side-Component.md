# Client-side JavaScript

Voor mijn client-side JavaScript code werk ik met de geoLocation web API. Hiermee haal ik de geografische locatie van de
gebruiker op en stuur dit door naar de server waar dan door middel van een data API de dichtstbijzijnde stad wordt
opgehaald. Wanneer de gebruiker geen JavaScript aan heeft staan moet het nog steeds mogelijk zijn om de dichtstbijzijnde
stad op te halen. Wanneer JavaScript uitstaat kan de gebruiker zijn lengte- en breedtegraad invoeren en zo zijn stad
ophalen.

## ES6 features die ik gebruik

- Ik maak standaard gebruik van `const` en/of `let` in plaats van `var`.
- Ook maak standaard gebruik `Arrow functions`
- Ik gebruik voor mijn fetch functie `Promises`

## Hoe heb ik mijn code opgebouwd?

Met deze functie zorg ik ervoor dat de code binnen deze functie pas wordt uitgevoerd wanneer het volledige HTML-document
is geladen. Omdat ik verder in mijn code de DOM manipuleer is het handig om de volledige code hierin te wrappen. Zo
worden eerst deze functies afgehandeld en daarna andere resources opgehaald zoals afbeeldingen en stijlen.

```javascript
document.addEventListener('DOMContentLoaded', () => {
})
```

Ik heb een button in mijn HTML waar ik een eventListener aan heb toegevoegd die luistert naar een click event. Bij het
klikken op deze knop wordt eerst de container waar de DOM-elementen in worden geïnjecteerd, geleegd. Hierna zet ik mijn
laad-indicator op `display: block` om een goede loading state weer te geven. Hierna wordt er gekeken of geolocation
ondersteund wordt door de browser. Zo niet wordt er een `alert` afgegeven dat geolocation niet ondersteund wordt. Als
dit wel het geval is wordt de functie `getCurrentPosition()` opgeroepen.

```javascript
const getLocationBtn = document.querySelector('#getLocation')
const container      = document.querySelector('#container')
const loadingDiv     = document.querySelector('#loading')

getLocationBtn.addEventListener('click', () => {
  container.innerHTML      = ''
  loadingDiv.style.display = 'block'

  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(sendPosition)
  } else {
    alert('Geolocation is not supported by this browser.')
  }
})
```

Zoals hierboven is te zien roep ik binnen de `getCurrentPosition()` functie mijn `sendPosition()` functie aan. Met deze
functie maak ik een request naar de server. Dit doe ik door een `POST` request te maken naar de `/location` route. Ik
geef de header `XMLHttpRequest` mee om te zorgen dat er in de server code hoe dan ook JSON terug komt i.p.v. mijn
EJS-template dat gerendered wordt wanneer er geen JavaScript is. Verder stuur ik hier de opgehaalde position coördinaten
mee via de body naar de server. Dit alles doe ik met een `Promise`, zodat
de request asynchroon verloopt en ik eventuele errors kan opvangen. Als de ontvangen response goed is, roep ik
de `createElements()` functie aan een geef ik hier de ontvangen data aan mee.

```javascript
const sendPosition = (position) => {
  fetch('/location', {
    method:  'POST',
    headers: {
      'Content-Type':     'application/json',
      Accept:             'application/json',
      'X-requested-With': 'XMLHttpRequest',
    },
    body:    JSON.stringify({
      latitude:  position.coords.latitude,
      longitude: position.coords.longitude
    })
  })
    .then(response => response.json())
    .then(data => createElements(data))
    .catch(error => console.error('Error:', error))
}
```

Met de `createElements()` functie injecteer ik html elementen in de DOM. Wanneer deze functie wordt aangeroepen verberg
ik de loading state. Ik loop over de cityData die wordt meegestuurd vanaf de server want dit is een `Array`. Voor iedere
stad (wat er bijna altijd maar 1 is), maak ik een `<h2/>`, `<h3/>`, `<h4/>` aan. Ik zet de waarde van de h2 gelijk aan
de `city.name`, de h3 gelijk aan de `city.country` en de h4 gelijk `city.state`. Alle gemaakte elementen voeg ik toe
aan de bestaande container in mijn HTML. Op deze manier kan ik de response van de server tonen.

```javascript
const createElements = (data) => {
  loadingDiv.style.display = 'none'
  data.cityData.forEach(city => {
    const h2       = document.createElement('h2')
    const h3       = document.createElement('h3')
    const h4       = document.createElement('h4')
    h2.textContent = city.name
    h3.textContent = city.country
    h4.textContent = city.state
    container.append(h2, h3, h4)
  })
}
```

## Browser Support

De geolocation API wordt voor 98.26% ondersteund door alle browsers. Een leuke website om dit na te gaan
is [https://caniuse.com/](https://caniuse.com/).