## Javascript Scope
Scope heeft te maken met de zichtbaarheid van variabelen. In JavaScript wordt scope bereikt door het gebruik van functies. Wanneer je bijvoorbeeld het keyword "var" gebruikt binnen een functie. Is de variable die je inzet private tegenover de functie, wat betekent dat die dus niet gezien kan worden buiten de functie. Maar wanneer er functies binnen die functie zijn kunnen die "inner" functies die variable dus wel "zien". Functies kunnen variabelen "zien" die erin worden gedeclareerd. Ze kunnen ook alles "zien" dat buiten hen is gedeclareerd, Maar ze kunnen nooit zien binnen een gedeclareerde functie die genest zijn in die functie. Dit wordt scope genoemd in JavaScript.

In Javascript Scope zijn er twee soorten:
* Local Scope
* Global Scope

### Local
Variables die gedeclareerd zijn binnen een JS functie, worden LOCAL tot die functie. Ze kunnen dus alleen aangeroepen worden binnen de functie.

**Voorbeeld**
```
// code here can NOT use carName

function myFunction() {
  var carName = "Volvo";

  // code here CAN use carName

}
```

### Bronnen
What is the difference between scope and context in JavaScript. (2021, 10 februari). Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/