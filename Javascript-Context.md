## Javascript Context
Context verwijst primair naar het gebruik van het trefwoord "this". De waarde van "this" hangt af van waar het wordt aangeroepen.
Als je dit in de globale ruimte aanroept, wordt het volledige window object geretourneerd. Dit komt doordat het window-object het startpunt is van alle code die we schrijven. Als we "this" aanroepen in de context van een nieuw object, zal het dat object retourneren, net zoals het het hele vensterobject heeft geretourneerd.


![Voorbeeld Context](https://github.com/fabian-vis/matching-app/blob/main/fotostech/voorbeeldcontext.png)

In het bovenstaande voorbeeld is een nieuw object gemaakt met de naam newContextObj. Wanneer de methode invokeThisInNewContext () wordt aangeroepen, retourneert het de volledige newContextObj.

Context is gerelateerd aan objecten. Het verwijst naar het object waar een functie toe behoord. Bijvoorbeeld: Binnen een functie wanneer je zegt this.accoutNumber, verwijs je naar eigenschap "accountNumber" wat weer behoord tot het object waar die functie toe behoord.

Context verwijst naar het object waar een functie toe behoord

```javascript
var obj = {
    foo: function() {
        return this;   
    }
};

obj.foo() === obj; // true
```

## Bronnen

What is the difference between scope and context in JavaScript. (2021b, februari 10). Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

ryanmorr. (z.d.). ryanmorr. Geraadpleegd op 3 maart 2021, van http://ryanmorr.com/understanding-scope-and-context-in-javascript/