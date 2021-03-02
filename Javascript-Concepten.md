## Progressive enhancement findings

Progressive enhancement betekent dat wij moeten de applicatie kunnen gebruiken, maar ook mensen die op een oude browser zitten of slecht internet hebben die moeten ook alle functionaliteiten kunnen gebruiken. Wel is waar misschien minder efficient of mooi.


_Progressive Enhancement is a powerful methodology that allows Web developers to concentrate on building the best possible websites while balancing the issues inherent in those websites being accessed by multiple unknown user-agents. Progressive Enhancement (PE) is the principle of starting with a rock-solid foundation and then adding enhancements to it if you know certain visiting user-agents can handle the improved experience._

**Bron:**
Progressive Enhancement: What It Is, And How To Use It? (2009, 22 april). Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

**Voorbeeld**

Ik wil inloggen op een website. dit moet voor iedereen mogelijk zijn. Je kan de stap van het laden van een nieuwe pagina laden weghalen met javascript. Dus de core van het laden staat maar als je bijvoorbeeld een browser hebt die het ondersteund wordt die feature beter door bijvoorbeeld het laden op dezelfde pagina te laten doen.


## Codeplan

### HTML

![HTMLcodeplan](https://github.com/fabian-vis/matching-app/blob/main/fotostech/HTMLcodeplan.png)

### HTML en CSS
![CSScodeplan](https://github.com/fabian-vis/matching-app/blob/main/fotostech/CSScodeplan.png)

Met de CSS wil ik een Gamer vibe creëren. In principe is er al een filter toegepast op de resultaten en deze laat ik op de pagina zien. Elk zwart blokje is een profiel met een foto, favoriete genre, waarop hij gamet en een mogelijkheid om die persoon te liken.

### HTML CSS en Javascript
![Javascript codeplan](https://github.com/fabian-vis/matching-app/blob/main/fotostech/Javascriptcodeplan.png)

De button veranderd van kleur zodra er op de button geklikt wordt en de gelikete persoon wordt toegevoegd aan een overzicht op een andere pagina.

## Javascript Context

Context is gerelateerd aan objecten. Het verwijst naar het object waar een functie toe behoord. Bijvoorbeeld: Binnen een functie wanneer je zegt this.accoutNumber, verwijs je naar eigenschap "accountNumber" wat weer behoord tot het object waar die functie toe behoord.

```
var obj = {
    foo: function() {
        return this;   
    }
};

obj.foo() === obj; // true
```
### Bronnen
What is the difference between scope and context in JavaScript. (2021, 10 februari). Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). Ryanmorr. http://ryanmorr.com/understanding-scope-and-context-in-javascript/

## Javascript Scope
Scope heeft te maken met de zichtbaarheid van variabelen. In JavaScript wordt scope bereikt door het gebruik van functies. Wanneer je bijvoorbeeld het keyword "var" gebruikt binnen een functie. Is de variable die je inzet private tegenover de functie, wat betekent dat die dus niet gezien kan worden buiten de functie. Maar wanneer er functies binnen die functie zijn kunnen die "inner" functies die variable dus wel "zien". Functies kunnen variabelen "zien" die erin worden gedeclareerd. Ze kunnen ook alles "zien" dat buiten hen is gedeclareerd, Maar ze kunnen nooit zien binnen een gedeclareerde functie die genest zijn in die functie. Dit wordt scope genoemd in JavaScript.

### Bronnen
What is the difference between scope and context in JavaScript. (2021, 10 februari). Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). Ryanmorr. http://ryanmorr.com/understanding-scope-and-context-in-javascript/

## feedback sessie 1

Visueel ziet het er goed uit. 
Code is netjes.
Nog een beetje stoeien met het javascript gedeelte
Hoe ga je progressive enhancement toepassen.
Button met een form erom heen die data meegeeft.
