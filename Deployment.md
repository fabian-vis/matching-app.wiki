## Deployment

## Wat heb je nodig?

Je moet NodeJS en NPM geïnstalleerd hebben.

## Hoe krijg je deze repo op je lokale computer?

1. In je CLI doe je ``` git clone https://github.com/fabian-vis/matching-app ```
2. CD naar je project folder
3. Je kan de benodigde NPM packages installeren door deze code in je CLI in te voeren: ``` npm install ```

## De database opzetten

1. Maak een MongoDB database aan, je kan [deze link](https://docs.mongodb.com/guides/server/drivers/) volgen

Hier is een visuele representatie van het cluster in MongoDB:

![database structuur](https://github.com/fabian-vis/matching-app/blob/main/fotostech/Databasestructuur.jpg)

2. Plak de juiste variable in het .env.example bestand:
```
MONGO_URI= de link
MONGO_DB= je database naam
MONGO_USER= je username
MONGO_PASS= je password 
```

3. Verander de naam van het .env.example bestand naar .env

## Scripts

Met het volgende script start je de server locaal
```
npm run start
```

Of je kan de server starten met nodemon
```
npm run watch
``` 