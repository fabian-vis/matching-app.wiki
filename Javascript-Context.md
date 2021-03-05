## Javascript Context

Context is gerelateerd aan objecten. Het verwijst naar het object waar een functie toe behoord. Bijvoorbeeld: Binnen een functie wanneer je zegt this.accoutNumber, verwijs je naar eigenschap "accountNumber" wat weer behoord tot het object waar die functie toe behoord.

Context verwijst naar het object waar een functie toe behoord

```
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