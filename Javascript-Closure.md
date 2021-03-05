# Wat is closure?

Closure is een feature in javascript waar een inner function toegang heeft tot de outer(enclosing) function's variabelen. In Javascript, closures wordt aangemaakt elke keer dat een function is aangemaakt.

### Een voorbeeld met lexical scoping:

```javascript
function init() {
  var name = 'Mozilla'; // name is a local variable created by init
  function displayName() { // displayName() is the inner function, a closure
    alert(name); // use variable declared in the parent function
  }
  displayName();
}
init();
```

Binnen in de functie init wordt een local variable aangemaakt genaamd name. Verder ziet je dat er binnen de functie init ook nog een andere functie wordt aangemaakt genaamd displayName. In displayName word geen var aangemaakt maar wordt wel gebruik gemaakt van de var name. displayName is een inner function en kan dus gebruik maken van de variable van de outer functions.

### Nog een closure voorbeeld:
```javascript
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
init();
```
Deze code werkt in principe hetzelfde als de code hiervoor. Alleen hier wordt de displayName inner functie gereturned van de outer function voordat hij ge-execute wordt. 

Dus: _A closure is the combination of a function and the lexical environment within which that function was declared. This environment consists of any local variables that were in-scope at the time the closure was created._


## Bronnen

Closures - JavaScript | MDN. (2021, 19 februari). mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4