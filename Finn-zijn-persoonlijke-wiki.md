# Wiki Finn Mulder
 ## **Leerdoelen**
Aan het begin van dit project had ik de volgende leerdoelen:
- Beter begrijpen hoe frontend en backend samenwerken
- Leren werken met Node.js en MongoDB
- Mijn communicatie binnen een team verbeteren

## Introductie
Tijdens het project TECH heb ik samen met mijn team gewerkt aan een website voor een house-evenement. Het idee hiervoor kwam omdat Thijn en Ruben langer het plan hadden om ooit zelf een evenement te organiseren. In deze wiki beschrijf ik mijn ontwikkeling aan de hand van de competenties. Ik vertel wat ik heb gedaan, wat ik heb geleerd en hoe ik binnen het team heb gewerkt. Mijn rol binnen het project was:

- meewerken aan wireframes en het prototype voordat we gingen coderen
- frontend pagina’s bouwen
- het ontwikkelen van het Login CMS (backend gedeelte)
- En het ontwikkelen van de pre-register functie, die de ingevoerde mails opslaat

## Competenties

## Oriënteren & Begrijpen
Tijdens de fase Oriënteren & Begrijpen hadden we het idee voor de website al vrij snel vastgesteld, omdat we dit al eerder hadden besproken. Vervolgens zijn we gaan nadenken over welke functionaliteiten de website moest bevatten en welke functionaliteiten binnen het CMS nodig waren.

Om inspiratie op te doen hebben we verschillende bestaande websites bekeken en geanalyseerd. Hieruit hebben we functies geselecteerd die wij zelf wilden toepassen in ons project.

Mijn bijdrage binnen de backend begon met het ontwikkelen van een login-systeem. In de lessen hadden we al een basis login gemaakt waarbij ingevoerde gegevens zichtbaar waren in de terminal. Dit is natuurlijk niet veilig, omdat wachtwoorden nooit zichtbaar mogen zijn. Daarom kon ik deze code niet direct gebruiken en ben ik zelf verder onderzoek gaan doen naar een veilige oplossing.

Hierbij kwam ik uit op het gebruik van bcrypt hashing. Met deze techniek worden wachtwoorden versleuteld opgeslagen, zodat ze niet leesbaar zijn voor ontwikkelaars of derden. Op deze manier wordt de veiligheid van gebruikersgegevens gewaarborgd.

Hoewel we een login-systeem hebben onderzocht en deels uitgewerkt in het CMS, bleek het uiteindelijk niet noodzakelijk voor de eindgebruikers van de website om daadwerkelijk in te loggen.

Als tweede backend-functionaliteit heb ik gekozen voor een pre-register systeem. Dit houdt in dat gebruikers hun e-mailadres kunnen achterlaten, zodat zij automatisch een e-mail ontvangen wanneer er nieuwe informatie beschikbaar is. Persoonlijk vind ik dit een waardevolle functie, omdat het laagdrempelig is voor gebruikers en helpt om betrokkenheid te creëren.

## Conceptualiseren & Verbeelden

## Prototypen & Uitwerken

## Evalueren

## Samen ontwerpen

## Week 1
### Coderen van pagina’s

In deze week zijn we gestart met het bouwen van de website. We verdeelden de taken en spraken af om dagelijks te werken en te pushen naar GitHub.

Ik werkte aan onderdelen zoals pagina’s (bijv. FAQ / detailpagina’s). Dit ging technisch goed, omdat ik al ervaring had met HTML, CSS en JavaScript.

Probleem:
- Er ontstond verwarring binnen het team over wie welke pagina maakte, waardoor er dubbel werk werd gedaan.

Wat ik heb geleerd:
- Duidelijke taakverdeling is essentieel
- Communicatie voorkomt frustratie en tijdverlies

Reflectie:
Ik had dit zelf eerder kunnen voorkomen door duidelijker te communiceren wat ik aan het doen was.

## Week 2
### Coderen van pagina’s

In deze week zijn we gestart met het bouwen van de website. We verdeelden de taken en spraken af om dagelijks te werken en te pushen naar GitHub.

Ik werkte aan onderdelen zoals pagina’s (bijv. FAQ / detailpagina’s). Dit ging technisch goed, omdat ik al ervaring had met HTML, CSS en JavaScript.

Probleem:
- Er ontstond verwarring binnen het team over wie welke pagina maakte, waardoor er dubbel werk werd gedaan.

Wat ik heb geleerd:
- Duidelijke taakverdeling is essentieel
- Communicatie voorkomt frustratie en tijdverlies

Reflectie:
Ik had dit zelf eerder kunnen voorkomen door duidelijker te communiceren wat ik aan het doen was.

## Week 3
### Overgang naar backend

In week 3 zijn we begonnen met het koppelen van de frontend aan de backend. We zijn gaan werken met Node.js en MongoDB.

Ook hebben we onze bestanden omgezet naar .ejs, zodat we met partials konden werken. Dit maakte de code overzichtelijker.

Wat ik heb geleerd:
- Werken met templates (EJS)
- Het koppelen van frontend en backend
- Structuur aanbrengen in code

## Oriënteren en begrijpen
In de eerste week hebben we als team een concept bedacht voor onze matching website. We kozen voor een platform gericht op evenementen en feesten, omdat dit goed past bij het idee van matchen op interesses.

Daarna zijn we begonnen met het maken van ontwerpen in Figma. Dit hielp mij om inzicht te krijgen in de structuur van de website en welke functionaliteiten nodig zijn.

Tijdens het project heb ik mij verdiept in zowel frontend als backend technieken. Omdat ik in de week van het ontwerpproces ziek was, heb ik zelfstandig onderzoek gedaan om dit in te halen.

Ik heb mij onder andere verdiept in:
- Responsive design
- Werken met partials (EJS)
- De koppeling tussen frontend en database (MongoDB)

Daarnaast heb ik onderzocht hoe de login-functionaliteit werkt en hoe gebruikersdata wordt opgeslagen en opgehaald uit de database.

Keuze:
Ik heb gekozen om met partials te werken, omdat dit ervoor zorgt dat herbruikbare onderdelen zoals het menu niet steeds opnieuw geschreven hoeven te worden.

Reflectie:
Doordat ik een deel van het proces heb gemist, moest ik meer zelfstandig uitzoeken. Dit heeft mij geholpen om beter te leren onderzoeken, maar ik had dit sneller kunnen oppakken door actiever contact te zoeken met mijn team.

## Conceptualiseren & verbeelden
Hoewel ik een deel van het initiële ontwerp heb gemist, heb ik wel bijgedragen aan de verdere uitwerking van het design.

Ik heb gewerkt aan:
- De homepagina voor verschillende schermformaten
- Het ontwerpen en uitwerken van het hamburger menu
- Het design van de loginpagina

Bij het maken van deze onderdelen heb ik rekening gehouden met gebruiksvriendelijkheid, zoals een duidelijke navigatie en een overzichtelijke structuur.

Reflectie:
Omdat ik later instroomde in het ontwerpproces, baseerde ik mijn keuzes vooral op bestaande designs. In de toekomst wil ik meer betrokken zijn bij het begin van het concept, zodat ik ook meer invloed heb op de richting van het ontwerp.


## Samenwerken met Git

We leerden werken met branches en het samenwerken via Git. In de praktijk vond ik dit soms lastig, vooral bij merge conflicts en het werken aan dezelfde bestanden.

Wat ik heb geleerd:
- Hoe branches werken
- Hoe belangrijk structuur en afspraken zijn binnen Git

Reflectie:
Ik wil beter worden in Git, zodat ik minder afhankelijk ben van anderen of hulpmiddelen.