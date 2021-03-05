## Refactoring

### Use meaningful and pronounceable variable names

**Bad**
```javascript
const yyyymmdstr = moment().format("YYYY/MM/DD");
```
**Good**
```javascript
const currentDate = moment().format("YYYY/MM/DD");
```

Ik mijn code heb ik gemerkt dat ik veel variabele een slechte naam heb gegeven. Daar ben ik pas achter gekomen toen ik door dit artikel ging lezen.
Hieronder een aantal voorbeelden van mijn code voor en na de verbetering:

**Before**
```javascript
const Collection = db.collection('personen')
```
**After**
```javascript
const personenCollection = db.collection('personen')
```

***

**Before**
```javascript
let naamenachternaamgebruiker = {
  voornaam: "Fabian", achternaam:"Vis", liked:[]
}
```
**After**
```javascript
let persoon = {
  voornaam: "Fabian", achternaam:"Vis", liked:[]
}
```
***

**Before**
```javascript
function likeFunction(klikevent) {
 
}
```
**After**
```javascript
function verwijderLike(klikevent) {
 
}
```

***


### Functions

Hoewel ik deze niet echt heb kunnen toepassen vind ik het wel belangrijk dat ik hem even op merk:

_Functions should do one thing_
_This is by far the most important rule in software engineering. When functions do more than one thing, they are harder to compose, test, and reason about. When you can isolate a function to just one action, it can be refactored easily and your code will read much cleaner. If you take nothing else away from this guide other than this, you'll be ahead of many developers._

**Bad**
```javascript
function emailClients(clients) {
  clients.forEach(client => {
    const clientRecord = database.lookup(client);
    if (clientRecord.isActive()) {
      email(client);
    }
  });
}
}
```
**Good**
```javascript
function emailActiveClients(clients) {
  clients.filter(isActiveClient).forEach(email);
}

function isActiveClient(client) {
  const clientRecord = database.lookup(client);
  return clientRecord.isActive();
}
```
