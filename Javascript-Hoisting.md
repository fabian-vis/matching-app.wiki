## Hoisting

Hoisting is een JavaScript-mechanisme waarbij variabelen en functieverklaringen naar de top van hun scope worden verplaatst voordat de code wordt uitgevoerd. Dit betekent dat ongeacht waar functies en variabelen worden gedeclareerd, ze naar de top van hun scope worden verplaatst, ongeacht of hun scope global of local is. het hoisting mechanisme beweegt alleen de declaraties. De assignments blijven staan.

Een voorbeeld bij **variable**:

```javascript
console.log(counter);
var counter = 1;
```
Dit hoort eigenlijk niet te werken omdat var counter onder de console.log aangemaakt wordt maar de javascript engine verplaatst de var declaratie naar de bovenkant van het script. Dus wat er eigenlijk gebeurd als de code wordt uitgevoerd is:

```javascript
var counter;

console.log(counter);
counter = 1;
```

**Function Hoisting** 
Net zoals bij variable kan de javascript engine met hoisting ook function declaraties naar de bovenkant van een script verplaatsen. 

Voorbeeld:
```javascript
let x = 20,
    y = 10;

let result = add(x,y);
console.log(result);

function add(a, b){
return a + b;
}
```
Hier wordt de add( ) function aangeroepen voordat hij gedefined wordt. Eigenlijk wordt de code dus weer zo uitgevoerd:

```javascript
function add(a, b){
    return a + b;
}

let x = 20,
    y = 10;

let result = add(x,y);
console.log(result);
```

## Overzicht
* JavaScript Hoisting vindt plaats tijdens de aanmaakfase van de uitvoeringscontext die de variabelen en functieverklaringen naar de bovenkant van het script verplaatst.
* De JavaScript-engine tilt de variabelen op die zijn gedeclareerd met het trefwoord **let**, maar initialiseert ze niet als de variabelen die zijn gedeclareerd met het trefwoord **var**.
* Functie-uitdrukkingen en arrow functions worden niet gehoists
## Bron

JavaScript Hoisting Explained By Examples. (2020, 30 april). JavaScript Tutorial. https://www.javascripttutorial.net/javascript-hoisting/

Sandhu, S. (2020, 18 oktober). What is Hoisting in JavaScript? - JavaScript in Plain English. Medium. https://javascript.plainenglish.io/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1

Wakio, M. (2021, 25 februari). Understanding Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript