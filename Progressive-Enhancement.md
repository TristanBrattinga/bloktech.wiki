# Progressive Enhancement

![1_GML-gS1uXZHrEOh_cb01Lg@2x](https://user-images.githubusercontent.com/96078643/231913437-f579810a-5430-4f89-b491-d9eb3ef72b32.jpg)

<sub>Bell, A. (2018, 13 augustus). The power of progressive enhancement - No Divide - Medium.
Medium. https://medium.com/no-divide/the-power-of-progressive-enhancement-98738766b009</sub>

## Wat is progressive enhancement

Bij het ontwikkelen van een progressive enhancement begin je altijd met de basisfunctionaliteit. Het is belangrijk dat
elk apparaat en dus elke gebruiker de mogelijkheid heeft om de website of applicatie te gebruiken. Door te starten met
de noodzakelijke functies, kan iedereen het gebruiken. Vervolgens kun je lagen toevoegen om de applicatie of website
beter of soepeler te maken. Deze toevoegingen zijn leuk om te hebben, maar niet noodzakelijk. Een goed voorbeeld zijn
animaties op de website of een dark mode. Het kan zijn dat sommige (oudere) browsers of apparaten deze animaties
mogelijk niet kunnen weergeven of overschakelen naar een donkere modus.

## Hoe heb ik progressive enhancement toegepast

Ik gebruik de geolocation Web API om de locatie van de gebruiker op te vragen, maar dit gebeurt aan de client-side van
de website. Wanneer een gebruiker geen toegang heeft tot JavaScript door extreem langzaam internet of een oudere browser
moeten mensen nog steeds hun locatie op kunnen halen. Door middel van een `<noscript/>` tag kan je HTML tonen wanneer er
geen JavaScript beschikbaar is. De noscript tag wordt bijna wel door iedere browser ondersteund, namelijk 96.9%. Op deze
website kan je dit checken: [caniuse.com](https://caniuse.com/?search=noscript). In mijn geval wordt er dus een
formulier getoond waar je een lengte- en breedtegraad kan invoeren om zo de dichtstbijzijnde stad op te halen. Dit
formulier wordt niet getoond wanneer er wel JavaScript is. Dit formulier is een `POST` request naar de server side en
daar wordt de API-call uitgevoerd.

```html

<section>
    <noscript>
        <form action="/location" method="post">
            <label>
                Latitude:
                <input type="number" name="latitude" data-no-arrow-control="true" placeholder="±DD.DDDD" step=".0001"
                       required />
            </label>
            <label>
                Longitude:
                <input type="number" name="longitude" data-no-arrow-control="true" placeholder="±DD.DDDD" step=".0001"
                       required />
            </label>
            <button type="submit">Submit</button>
        </form>
    </noscript>
    <button id="getLocation" class="primary-btn">Retrieve Location</button>
</section>

```

Wanneer de header `XMLHttpRequest` niet wordt meegegeven, wat standaard niet gebeurt met een normaal formulier belandt
de code in het `res.render` gedeelte en wordt de cityDate meegegeven aan dit EJS-template.

```javascript
app.post('/location', async (req, res) => {
  const { latitude, longitude, jsEnabled } = req.body
  const url                                = `https://api.api-ninjas.com/v1/reversegeocoding?lat=${latitude}&lon=${longitude}`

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

In het EJS-template check ik of er überhaupt cityData is en zo niet toon ik een error state `Geen stad kunnen vinden..`.
Als er wel cityData is, loopt hij hier overheen en geeft hij de data weer in de HTML.

```html
<h1>Your location:</h1>
<div id="container">
    <noscript>
        <% if (cityData) { %>
        <% cityData.forEach(city => { %>
        <h2>City: <%= city.name %></h2>
        <h3>Country: <%= city.country %></h3>
        <h4>State: <%= city.state %></h4>
        <% }) %>
        <% } else { %>
        <p>Geen stad kunnen vinden...</p>
        <% } %>
    </noscript>
</div>
<div id="loading"></div>
```

Ik geef expliciet vanuit de client-side wel de `XMLHttpRequest` header mee en hierdoor landt de code in het blok waarbij
er JSON wordt teruggestuurd.

```javascript
headers: {
  'Content-Type'
:
  'application/json',
    Accept
:
  'application/json',
    'X-requested-With'
:
  'XMLHttpRequest',
}
```

```javascript
if (req.get('X-Requested-With') === 'XMLHttpRequest') {
  // Client-side JavaScript expects JSON
  res.status(200).json({
    status: 'success',
    cityData
  })
}
```

Op deze manier kan ik hoe dan ook de dichtstbijzijnde stad ophalen of een gebruiker nou beschikt over JavaScript of
niet.

***
Sources used:

* Progressive Enhancement: What It Is, And How To Use It? — Smashing Magazine. (2009, 22 april). Smashing
  Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/
* Bell, A. (2018, 13 augustus). The power of progressive enhancement - No Divide - Medium.
  Medium. https://medium.com/no-divide/the-power-of-progressive-enhancement-98738766b009