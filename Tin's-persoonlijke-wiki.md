# Welkom dit is Tin's logboek 🎯 
In deze persoonlijke wiki reflecteer ik op mijn rol binnen het team en de persoonlijke ontwikkeling die ik doormaak.

## Week 1 
### Orienteren en begrijpen 🧠
Tijdens het eerste werkgroep hebben mijn team en ik besloten wat voor soort matching-website we willen maken. Dit bleek vrij eenvoudig: we vinden allemaal feesten leuk en merkten dat er behoefte is aan een website waarmee evenementen snel opgezocht, gefilterd en getoond kunnen worden op basis van persoonlijke voorkeuren.

Toen we dit besloten hadden, bespraken we hoe we de website gaan bouwen. We kwamen overeen dat het handig is om te beginnen met HTML, CSS en JavaScript, nadat het ontwerpproces is afgerond. 

Toen alles duidelijk werd besproken gingen we beginnen met het ontwerpen van de website via Figma. 
Het eerste ontwerp werd uiteindelijk dit:

### Conceptualiseren en verbeelden 💡

| ![Afbeelding 1](https://github.com/user-attachments/assets/f03ae08c-e52b-4f5d-9240-b47aa7204d6d) | ![Afbeelding 2](https://github.com/user-attachments/assets/e0f2290b-5a2d-43cf-b33e-8625dbdcec31) | ![Afbeelding 3](https://github.com/user-attachments/assets/0702a8b1-4f28-4ca3-aa70-8e9e31b5b8c3) |
|---|---|---|
| ![Afbeelding 4](https://github.com/user-attachments/assets/0f8ad3f9-0902-49f6-a5e1-bff41dd10512) | ![Afbeelding 5](https://github.com/user-attachments/assets/da477bea-d8f1-458d-a53c-a90714cd64a1) | ![Afbeelding 6](https://github.com/user-attachments/assets/f7b23aee-ef32-4853-a3f9-cf801e2ef3a8) |
| ![Afbeelding 7](https://github.com/user-attachments/assets/dde673be-35e6-49c4-816f-2f3d08d2e2b7) | ![Afbeelding 8](https://github.com/user-attachments/assets/e1175d3d-9c53-4745-a335-e48f78b7a4b4) | ![Afbeelding 9](https://github.com/user-attachments/assets/0a7eff8e-599b-4b53-a7e8-6) |
| ![Afbeelding 10](https://github.com/user-attachments/assets/0c20a716-49ce-4319-b624-4b730a5e2c54) | ![Afbeelding 11](https://github.com/user-attachments/assets/a472a02d-3550-4f7b-b2e8-792e54738180) | ![Afbeelding 12](https://github.com/user-attachments/assets/c36543b2-2071-4728-a6dc-f69860bb4138) |
| ![Afbeelding 13](https://github.com/user-attachments/assets/06e25d7e-6b37-4d2d-ab55-8e1491ba98aa) |  |  |


## Week 2 
### Het coderen van de pagina's 👨🏻‍💻
In deze week waren we al klaar met het ontwerpen van de schermen. We gingen uiteindelijk verdelen wie wat zou gaan doen. En hadden ook afgesproken om elke dag te gaan pushen. Ik kreeg voor de eerste week de taak om de FAQ en Houserules pagina te maken met html,css en js. Het proces ging lekker soepel en ik liep niet echt tegen problemen aan sinds ik al in de voorgaande blokken al met deze talen heb gewerkt.

Na het afronden van die 2 pagina's maakte ik gelijk de detail evenement pagina. Het proces daarvan was erg simpel, maar ik merkte zelf wel dat er een lack of communication is. Ik was al bezig en had mijn naam boven de figma bord staan dat ik die pagina zou maken, maar Ruben heeft in de tussen tijd ook die pagina lopen te maken. Het was wel frustrerend aan mijn kant, omdat ik wel gewoon mijn tijd erin stak en uiteindelijk een ander persoon het heeft gedaan.
Om dit te voorkomen bij een volgend team project laat ik mijn teamgenoten duidelijk weten welke pagina's ik ga coderen. 

### Samenwerken via git 👥
TIjdens de les leerde we hoe we via git samen in een team kunnen werken en op aparte branches onze eigen code schrijven en dan pushen naar de main. Mijn persoonlijke ervaring hiermee was erg frustrerend, want het komt ook doordat we later in de proces mongoDB gebruiken en moesten er natuurlijk code's in de server.js aangepast worden. Deze problemen zouden niet opgelost kunnen worden zonder gebruik van chatgpt, wat ik zelf wel jammer vindt natuurlijk. Daarnaast hield niet iedereen aan de regel om elke dag te pushen dus kon ik hierdoor mijn progressie niet pijlen met de andere van wat ze hadden gemaakt. 



## Week 3 
### Omzet fase 🔨
Tijdens de derde week waren we grotendeels al klaar met alle pagina's het html,css en js gedeelte coderen. Mijn teamgenoot Thijn had een mongoDB orginisatie aangemaakt en alv gelinkt met ons project. We begonnen op dit moment meer de CMS gedeelte te coderen wat veel data vroeg. Sinds alles nog in basis html zat moesten we dat natuurlijk even weer aanpassen naar ".ejs" bestanden zodat we partials ook kunnen gebruiken. Hierdoor hoeven we niet constant dubbele code's te schrijven en kunnen we het gemakkelijk met 1 line of code de navigatie balk erin zetten. 

### MongoDB issues 😪
Toen de mongoDB was aangemaakt was het al verbonden met de server.js bestanden etc. Na dat ik alle nieuwe bestanden had gepulled, merkte ik dat ik niet "npm start" kon uitvoeren in de terminal. Na het bekijken van de probleem samen met ivo bleek het misschien te zijn dat ik op een andere ip adres zou zitten en dat nog niet heb toegevoegd aan de orginisatie. We besloten daarnaast als oplossing een open ip adres te gebruiken dus de 0.0.0.0 zodat iedereen toegang kan krijgen. Na dat doen bleek het nogsteeds niet te werken. Na een lange observatie en chatgpt prompts bleek de oplossing heel simpel te zijn.

Ik was blijkbaar in mijn eigen orginisatie en niet die van Thijn, na het wisselen en mijn ip adres hebben toegevoegd werkte alles helemaal top. 



## Week 4 
### Database events pagina
Mijn taak was dus om de cms/events pagina werkend te maken met mongoDB. Dat wilt dus basically zeggen dat ik via de createEvents functie data invoer zoals, locatie, datum, en naam. Deze gegevens worden dan opgestuurd naar MongoDB en word dan ook meteen te zien op de cms/events pagina. Hieraan werken vond ik best moeilijk maar interessant. Het motiveerde me eigenlijk alleen meer om het werkend te maken. Ik zou zelf dit eigenlijk willen toepassen op persoonlijke projecten hiermee blijven oefenen sinds ik denk dat ik hier oprecht later iets aan heb. 
<br> <img src="https://github.com/user-attachments/assets/d0509295-94e6-4def-87dd-44fa8ebdb092" width="500">


### Wiki/DR template 
Wat moet er in een individuele logboek staan? Zodat het makkelijk overgezet kan worden als design rationale?
- Orienteren en begrijpen 
- Conceptualiseren 
- Feedback en tegenslagen 
- Evaluatie 
- Hoogte punt tijdens het project van waar je het meest 


##week 5 
###Filter functie op de evenement pagina maken
Voor dat ik de filter functie werkend kon maken, moest ik in ieder geval alle data hebben die ik kan filteren. Hiervoor had ik verschillende data laten maken via de cms create event page vanuit die pagina sturen we data als locatie, evenement naam en datums op naar de database. Het idee is nu dat we op de evenementen pagina de filter functie de opties van filteren zich automatisch aanpast op beschikbare locaties. Dus als er alleen evenementen van amsterdam in de database zitten, dan zien we als gebruiker alleen de filter optie amsterdam. Zo voorkomen we dat we constant locaties moeten toevoegen en scheelt ons minder veel moeite als we bijvoorbeeld nog een nieuwe locatie erbij komt. 
Dus kortaf: 
- de filter opties komen uit de database 
- Als er een nieuwe locatie wordt toegevoegd -> verschijnt automatisch in de filter 
- de gebruiker kan dan filteren op beschikbare locaties. 



