# Week 1

## Intro 

Ik ben begonnen met de theorie. Ik vond dit aan het begin erg lastig en best overweldigend. Ik heb geprobeerd de opdrachten te maken van FreeCodeCamp maar ik kwam er niet helemaal uit. Toen ben ik zelf maar gaan zoeken op het internet gaan zoeken.  

Allereerst ben ik gaan zoeken naar hoe ik een package.json file moet opstellen. Ik ben toen op deze link gekomen: -, -. (z.d.). HeyNode. HeyNode. Geraadpleegd op 5 februari 2021, van https://heynode.com/tutorial/create-packagejson-file Deze website was super chill voor mij omdat het stap voor stap uitlegde wat ik moest doen. Bijvoorbeeld dat je een template package.json file kunt maken door npm init in te typen in de terminal. Vervolgens heb ik het package.json file helemaal ingevuld en 2 NPM package toegevoegd. camelcase als dependencie en nodemon als devdependencie. Daarna heb ik een kleine script toegevoegd om te kijken of ik deze kon runnen via de terminal.

## Theorie

**Require**

Met require method kan je local javascript modules in node.js laden.

What is this Javascript “require”? (2012, 28 maart). Stack Overflow. https://stackoverflow.com/questions/9901082/what-is-this-javascript-require#:%7E:text=The%20require()%20method%20is,use%20the%20require()%20method

**Dependencies VS devDependencies**
Dependencies zijn modules die required zijn tijdens runtime en devDependencies zijn alleen required tijdens development.

Avery, D. (2018, 21 juni). NPMmmm #1: Dev Dependencies, Dependencies - Dylan Avery. Medium. https://medium.com/@dylanavery720/npmmmm-1-dev-dependencies-dependencies-8931c2583b0c#:%7E:text=The%20difference%20between%20these%20two,are%20also%20required%20at%20runtime.

**Global vs local**


Copes, F. (2018, 16 augustus). npm global or local packages. flaviocopes. https://flaviocopes.com/npm-packages-local-global/
The main difference between local and global packages is this:

local packages are installed in the directory where you run npm install <package-name>, and they are put in the node_modules folder under this directory
global packages are all put in a single place in your system (exactly where depends on your setup), regardless of where you run npm install -g <package-name>
In your code, they are both required in the same way:

require('package-name')
