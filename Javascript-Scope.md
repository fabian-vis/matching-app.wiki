## Javascript Scope
Scope heeft te maken met de zichtbaarheid van variabelen. In JavaScript wordt scope bereikt door het gebruik van functies. Wanneer je bijvoorbeeld het keyword "var" gebruikt binnen een functie. Is de variable die je inzet private tegenover de functie, wat betekent dat die dus niet gezien kan worden buiten de functie. Maar wanneer er functies binnen die functie zijn kunnen die "inner" functies die variable dus wel "zien". Functies kunnen variabelen "zien" die erin worden gedeclareerd. Ze kunnen ook alles "zien" dat buiten hen is gedeclareerd, Maar ze kunnen nooit zien binnen een gedeclareerde functie die genest zijn in die functie. Dit wordt scope genoemd in JavaScript.

In Javascript Scope zijn er twee soorten:
* Local Scope
* Global Scope

### Local
Variables die gedeclareerd zijn binnen een JS functie, worden LOCAL tot die functie. Ze kunnen dus alleen aangeroepen worden binnen de functie.

**Voorbeeld**
```javascript
// code here can NOT use carName

function myFunction() {
  var carName = "Volvo";

  // code here CAN use carName

}
```

### Global

Een variable die gedeclareerd is buiten een functie wordt GLOBAL. Dit betekent dat alle script en functies op de pagina deze variable kunnen gebruiken.

**Voorbeeld**
```javascript
var carName = "Volvo";

// code here can use carName

function myFunction() {

  // code here can also use carName

}
```
### Bronnen
What is the difference between scope and context in JavaScript. (2021, 10 februari). Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

JavaScript Scope. (z.d.). w3schools.com. Geraadpleegd op 2 maart 2021, van https://www.w3schools.com/js/js_scope.asp

Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). Ryanmorr. http://ryanmorr.com/understanding-scope-and-context-in-javascript/
