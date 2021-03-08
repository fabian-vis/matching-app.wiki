## Wat is een template-engine
Javascript templating zorgt ervoor dat je HTML en JS clean blijven door de de applicatie logica te scheiden.

De template-engine is verantwoordelijk voor:
* verbinding maken met het datamodel
* het verwerken van de code gespecificeerd in de bronsjablonen
* het sturen van de uitvoer naar een specifieke pijplijn, tekstbestand of stream.
Bovendien bieden sommige template engines extra configuratie-opties. Een template engine wordt gewoonlijk opgenomen als een onderdeel van een web template systeem of applicatie framework, en kan ook worden gebruikt als preprocessor of filter.

## Onderzoek Templating engines

**Wat ik van Pug vind:**
De pagina ziet er een beetje overweldigend uit. Ik vind de getting started een beetje onduidelijk en lastig te begrijpen voor een beginner zoals ik. Daarom krijg ik een beetje het gevoel dat Pug niet geschikt is voor mij als beginner.

Voorbeeld van PUG gebruik:
```javascript
const pug = require('pug');

// Compile template.pug, and render a set of data
console.log(pug.renderFile('template.pug', {
  name: 'Timothy'
}));
// "<p>Timothy's Pug source code!</p>"
```

**Wat ik van EJS vind:**
Toen ik op de pagina van EJS kwam werd ik begroet met een fijne one pager. Er werd eerst snel uitgelegd wat EJS is met wat quote's die ik als beginner ook begreep. Ik vind de getting started guide er fijn uitzien omdat ik stap voor stap wordt meegenomen wat ook weer fijn is voor mij als beginner.
Ik vind de manier waarop EJS geïmplementeerd wordt fijn. Dit wordt gedaan doormiddel van <% {insert code} %>. De documentatie is wel aan de magere kant.

Voorbeeld van EJS gebruik:
```javascript
<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
```
**Wat ik van Handlebars vind:**
Ook bij handlebars werd ik begroet met een fijne pagina met wat quotes. De documentatie is heel uitgebreid wat erg fijn is. Ik vind dat handlebars soms teveel op HTML lijkt waardoor het soms een beetje verwarrend is. 

Voorbeeld van Handlebars gebruik:
```javascript
<p>{{firstname}} {{lastname}}</p>
```
## Mijn keuze
Ik heb de keuze gemaakt om EJS te gebruiken. Ik vind deze manier van templating engine het fijnst omdat het het meeste onderscheid maakt tussen normale HTML en EJS code. Ondanks dat de documentatie schaars is heb ik veel informatie weten te vinden op het internet dus ik denk dat ik mijn weg wel kan vinden met EJS.


## EJS gebruiken
Allereerst zeggen we tegen Express dat we EJS gebruiken
```javascript
app.set('view engine', 'ejs');
app.set('views', 'views');
```

Hier gebruiken we EJS om de templates te renderen
```javascript
app.get('/', (req, res) => {
        res.render('pages/home.ejs')
      })
```

Hier zetten we dynamische data op onze HTMl pagina's
```javascript
<h2>Welcome <%= profiel.voornaam %> <%= profiel.achternaam %></h2>
```

Dit is een for loop die je kan gebruiken op de HTML pagina's
```javascript
 <% personen.forEach(function(persoon) { %>
    <li>
       <h1><%= persoon.persoon %></h1>
       <button data-id="<%=persoon._id%>">Verwijder</button>
    </li>
 <% });%>
```
## Bronnen

JavaScript Templating: What is Templating? (2014). JavaScript Templating: What is Templating?, 1–2. https://medium.com/@BuildMySite1/javascript-templating-what-is-templating-7ff49d97db6b

Sev, C. (2021, 24 januari). How To Use EJS to Template Your Node Application. DigitalOcean. https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application

Getting Started – Pug. (z.d.). PUG. Geraadpleegd op 5 maart 2021, van https://pugjs.org/api/getting-started.html

EJS -- Embedded JavaScript templates. (z.d.). EJS. Geraadpleegd op 5 maart 2021, van https://ejs.co/

Handlebars. (z.d.). Handlebars. Geraadpleegd op 5 maart 2021, van https://handlebarsjs.com/

Ivanovs, A. (2020, 7 augustus). Top 17 Templating Engines for JavaScript 2020. Colorlib. https://colorlib.com/wp/top-templating-engines-for-javascript/

Using template engines with Express. (z.d.). expressjs. Geraadpleegd op 5 maart 2021, van https://expressjs.com/en/guide/using-template-engines.html