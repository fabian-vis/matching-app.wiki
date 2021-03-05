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