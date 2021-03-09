## Text Editor
Visual Studio Code

## Text Editors Themes

Ik heb alle standaard themes van visual studio code even geprobeerd en ben uiteindelijk bij Solarized Dark gebleven. Het is voor mij een fijn theme wat niet teveel contrast heeft en niet te fel is.

![EditorThemes](https://github.com/fabian-vis/matching-app/blob/main/fotostech/Texteditortheme.png)

## Text Editor Settings

Ik ben door de text editor settings heen geweest en heb de auto save setting aangezet. Verder heb ik mijn font gewoon op standaard gehouden omdat ik te vrede ben met het standaard font.

## Text Editor Extensions

Voor dit blok maakte ik al gebruik van visual studio code. Ik heb toen op internet gezocht naar de beste extensions die veel mensen aanbevolen. Ik heb toen een aantal van deze extensions gedownload. Voorbeelden zijn: Live Server, vscode-icons en Color Highlights.

![Extensions](https://github.com/fabian-vis/matching-app/blob/main/fotostech/extensions.png)

## Linting

_Linter is a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs._
Wikipedia contributors. (2021, 12 februari). Lint (software). Wikipedia. https://en.wikipedia.org/wiki/Lint_%28software%29

De eerste linters werden gebruikt om de broncode te controleren en mogelijke optimalisaties voor compilers te vinden. Maar in de loop van de jaren zouden veel andere controles en analyses in het pluisproces worden opgenomen.

Het gebruik van linters heeft ook veel ontwikkelaars geholpen om betere code te schrijven voor niet-gecompileerde programmeertalen. Omdat er bijvoorbeeld geen compilatietijdfouten zijn, typefouten, syntaxisfouten, gebruik van niet-gedeclareerde variabelen, oproepen naar niet-gedefinieerde of verouderde functies, waardoor ontwikkelaars het sneller kunnen oplossen en bugs kunnen worden verminderd voordat ze worden uitgevoerd.

Guimarães, G. (2020, 4 december). What is a linter and why your team should use it? SourceLevel. https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it

## Ik heb voor ESLint gekozen omdat:
* Op het internet veel documentatie te vinden is voor ESLint
* Het de meeste recommanded Linter is.
* Ik de Tutorial van WesBos volgte en ook hij ESLint gebruikte

Ik heb ESLint en Prettier geinstalleerd. Ik heb de tutorial van WesBos geprobeerd te volgen alleen werkte het niet helemaal lekker. Ik wil hier misschien later nog even naar gaan kijken. https://www.youtube.com/watch?v=lHAeK8t94as&ab_channel=WesBos

Ik ben op zoek gegaan naar een wat simpelere tutorial en heb toen deze gevolgd: https://www.youtube.com/watch?v=qhuFviJn-es&ab_channel=freeCodeCamp.org.

Ik heb een eslintrc.js file aangemaakt en daar wat standaard code ingevoerd: 
```javascript
module.exports = {
    'env': {
        'browser': true,
        'es2021': true
    },
    'extends': 'eslint:recommended',
    'parserOptions': {
        'ecmaVersion': 12,
        'sourceType': 'module'
    },
    'rules': {
        'linebreak-style': [
            'error',
            'unix'
        ],
        'quotes': [
            'error',
            'single'
        ],
        'semi:': [
            'error',
            'always'
        ]
    }
};
```

Wat ik voornamelijk chill vind aan deze rules in de linter is dat het me forceert consistent te zijn. Zoals je bij quotes kan zien staat hij op single. Dit zorgt ervoor dat er een error komt als ik een string met "double quotes" gebruik. Erg fijn!


