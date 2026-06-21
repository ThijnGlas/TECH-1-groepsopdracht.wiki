# Wiki Ruben Verhoeven

## Introductie
Tijdens het project TECH heb ik samen met mijn team gewerkt aan een website voor een house-evenement. Het idee hiervoor kwam omdat Thijn en ik al langer het plan hadden om ooit zelf een evenement te organiseren. Toen we hoorden dat we een website mochten bouwen mét backend, vonden we dit een goede kans om dat idee echt uit te werken.
In deze wiki beschrijf ik mijn ontwikkeling aan de hand van de competenties. Ik vertel wat ik heb gedaan, wat ik heb geleerd en hoe ik binnen het team heb gewerkt.

**Mijn rol binnen het project was:**
* meewerken aan wireframes en het prototype voordat we gingen coderen
* frontend pagina’s bouwen
* het ontwikkelen van het Artists CMS (backend gedeelte)

## Competenties;
## 1. Oriënteren & Begrijpen
### Begin van het project
In het begin moesten we als team bedenken wat voor website we wilden maken. We waren hier eigenlijk vrij snel uit, omdat Thijn en ik al eerder hadden gesproken over een eigen house-event. Daardoor voelde het project meteen serieus en realistisch.

Ik heb nagedacht over vragen zoals:
* Wat moet een bezoeker kunnen doen op de website?
* Welke dingen moeten wij als admin zelf kunnen aanpassen via een CMS?
Door hierover te praten kreeg ik een duidelijk beeld van wat we wilden bouwen.

### Eerste technische idee
Mijn eerste idee voor de backend was om een weer-API toe te voegen. Bij dit idee had Ivo geholpen. Dat leek mij leuk, omdat het weer natuurlijk invloed heeft op evenementen. Bezoekers kunnen bijvoorbeeld vooraf zien wat voor weer het wordt op de dag van het evenement.
Voordat ik dit idee verder uitwerkte, heb ik onderzocht hoe weer-API's werken. Ik heb gekeken naar diensten zoals OpenWeatherMap en WeatherAPI. Deze API's maken het mogelijk om via een request actuele weersinformatie op te halen, zoals temperatuur, neerslag en windkracht (OpenWeatherMap, z.d.; WeatherAPI, z.d.).

### Technisch onderzoek 1: Weer-API's vergelijken
Mijn eerste technische idee was om een weer-API toe te voegen aan de website. Omdat onze website gaat over evenementen, leek het mij handig als bezoekers konden zien wat voor weer het wordt op de dag van een evenement.

**Mijn onderzoeksvraag was:**
Welke weer-API is het meest geschikt voor een evenementenwebsite waarbij bezoekers snel weersinformatie kunnen bekijken?

**Om dit te onderzoeken heb ik gekeken naar drie mogelijke oplossingen:**
* OpenWeatherMap
* WeatherAPI
* Meteostat

**Ik heb deze opties vergeleken op de volgende punten:**
* hoe makkelijk de API te gebruiken is
* of er duidelijke documentatie is
* welke data je kunt ophalen
* of het past bij ons project
* wat de voor- en nadelen zijn

**Wat bedoel ik met documentatie?**
Met documentatie bedoel ik de uitleg die een API-aanbieder geeft over hoe je hun API moet gebruiken. Goede documentatie laat bijvoorbeeld zien:
* welke URL je moet aanroepen
* welke parameters je moet meesturen
* hoe je een API-key gebruikt
* hoe de data terugkomt
* voorbeelden van requests en responses

Voor mij was dit belangrijk, omdat backend development nog nieuw voor mij was. Als de documentatie duidelijk is, kan ik sneller begrijpen hoe ik de API moet koppelen aan mijn eigen project.

### Wat is een API-key?
Tijdens mijn onderzoek kwam ik erachter dat veel API's werken met een API-key. Zowel OpenWeatherMap als WeatherAPI maken gebruik van een API-key om aanvragen te identificeren en te beheren (OpenWeatherMap, z.d.; WeatherAPI, z.d.).

Een API-key is een unieke code die je krijgt wanneer je een account aanmaakt bij een API-aanbieder. Deze code werkt als een soort digitale sleutel. Wanneer een website een verzoek naar de API stuurt, wordt de API-key meegestuurd. Op die manier weet de aanbieder wie de aanvraag doet en hoeveel aanvragen er worden gebruikt.

**Een API-key wordt gebruikt om:**
* gebruikers te identificeren
* misbruik te voorkomen
* het aantal aanvragen te beperken
* onderscheid te maken tussen gratis en betaalde accounts

**Een voorbeeld van een API-request met een API-key ziet er als volgt uit:**
https://api.openweathermap.org/data/2.5/weather?q=Amsterdam&appid=JOUW_API_KEY

In dit voorbeeld is appid=JOUW_API_KEY de sleutel waarmee OpenWeatherMap weet dat de aanvraag van mijn applicatie afkomstig is.

**Mogelijke nadelen van een API-key**
* Extra beveiliging nodig Een API-key moet geheim blijven. Als iemand anders jouw API-key gebruikt, kan die persoon aanvragen doen namens jouw applicatie. Daarom moet een API-key veilig worden opgeslagen, bijvoorbeeld in een .env bestand.
* Limieten op gebruik Veel API-aanbieders hanteren een limiet op het aantal aanvragen dat je mag doen met een API-key. Bij gratis accounts is deze limiet vaak lager. Wanneer je deze limiet overschrijdt, werkt de API mogelijk tijdelijk niet meer.
* Afhankelijkheid van een externe dienst Als de API-aanbieder problemen heeft of besluit zijn voorwaarden aan te passen, kan dit invloed hebben op jouw applicatie. Zonder geldige API-key krijg je vaak geen toegang meer tot de data.
* Beheer van sleutels Wanneer een API-key uitlekt, moet deze vervangen worden. Dit betekent extra beheerwerk voor de ontwikkelaar.

Tijdens dit onderzoek heb ik dus geleerd dat een API-key nooit openbaar in de frontend geplaatst moet worden. Wanneer een API-key zichtbaar is in de broncode van een website, kunnen anderen deze gebruiken. Daarom worden API-keys meestal opgeslagen in een .env bestand op de server.

**Wat ik hiervan heb geleerd**
Door dit onderzoek begreep ik beter hoe websites communiceren met externe diensten. Ik leerde niet alleen hoe een API werkt, maar ook waarom beveiliging belangrijk is bij het gebruik van externe data. Deze kennis kwam later ook van pas tijdens het werken met MongoDB en andere onderdelen waarbij we gebruikmaakten van omgevingsvariabelen in een .env bestand.

## Vergelijking verschillende API’s
### OpenWeatherMap
OpenWeatherMap is een bekende weer-API waarmee actuele weersinformatie, voorspellingen en andere weergegevens kunnen worden opgehaald (OpenWeatherMap, z.d.). Je kunt bijvoorbeeld data ophalen zoals temperatuur, wind, neerslag en algemene weersomstandigheden.
Een voordeel van OpenWeatherMap is dat er uitgebreide documentatie beschikbaar is (OpenWeatherMap, z.d.). In de documentatie staan voorbeelden van API-calls, uitleg over parameters en voorbeelden van responses. Dit maakt het makkelijker om te begrijpen hoe je de API moet gebruiken.

**Voordelen:**
* veel documentatie beschikbaar
* geschikt voor actuele weersinformatie
* veel voorbeelden online te vinden
* goed te gebruiken met JavaScript en Node.js

**Nadelen:**
* het gebruik van een API-key brengt extra beveiliging en beheer met zich mee.
* sommige functies zitten achter betaalde plannen
* je bent afhankelijk van een externe dienst

Voor mijn project zou OpenWeatherMap een logische keuze zijn geweest als ik echt een weerfunctie had gebouwd. Het is duidelijk, bekend en goed gedocumenteerd.

### WeatherAPI
WeatherAPI is een weer-API waarmee actuele weersinformatie, voorspellingen en aanvullende weergegevens kunnen worden opgehaald (WeatherAPI, z.d.). Deze API geeft data terug in JSON en XML. Dat is handig, omdat JSON goed te gebruiken is in JavaScript.
Volgens de documentatie biedt WeatherAPI duidelijke uitleg over beschikbare endpoints en de structuur van de teruggegeven data (WeatherAPI, z.d.). Daardoor is deze API ook redelijk makkelijk te begrijpen voor iemand die nog niet veel ervaring heeft met API’s.

**Voordelen:**
* duidelijke documentatie
* JSON-data is goed te gebruiken in JavaScript
* geschikt voor actuele weersinformatie
* relatief makkelijk op te zetten

**Nadelen:**
* Het gebruik van een API-key brengt extra beveiliging en beheer met zich mee.
* gratis versie heeft beperkingen
* je bent afhankelijk van een externe dienst

WeatherAPI lijkt voor een schoolproject ook een goede optie. Het is iets simpeler en overzichtelijk, maar voor mijn gevoel is OpenWeatherMap bekender en daardoor makkelijker om extra voorbeelden of uitleg over te vinden.

### Meteostat
Meteostat richt zich voornamelijk op historische weer- en klimaatdata afkomstig van weerstations wereldwijd (Meteostat, z.d.). De documentatie van Meteostat richt zich sterk op gebruik binnen Python voor data-analyse en onderzoekstoepassingen (Meteostat, z.d.). Daardoor past Meteostat minder goed bij mijn oorspronkelijke idee, omdat ik vooral actuele weersinformatie voor bezoekers wilde tonen.

Meteostat heeft wel documentatie, maar het voelt minder direct geschikt voor een simpele JavaScript/Node.js website. Een deel van de documentatie richt zich op Python, data-analyse en historische datasets. Daardoor is het voor mijn project minder makkelijk te gebruiken dan OpenWeatherMap of WeatherAPI.

**Voordelen:**
* goed voor historische weerdata
* handig voor onderzoek en data-analyse
* open databronnen

**Nadelen:**

**Minder gericht op simpele actuele weersinformatie voor bezoekers**

Meteostat richt zich vooral op uitgebreide weer- en klimaatdata. Voor mijn idee wilde ik bezoekers van de website vooral snel laten zien wat het actuele weer of de weersverwachting voor een evenement was. API's zoals OpenWeatherMap en WeatherAPI zijn hier meer op gericht en bieden deze informatie direct aan.

**Minder logisch voor een Node.js website**

Ons project is gebouwd met JavaScript en Node.js. Meteostat wordt veel gebruikt binnen projecten die zijn gebouwd met Python. Python is een programmeertaal die vaak wordt gebruikt voor data-analyse, onderzoek en het verwerken van grote hoeveelheden gegevens. Omdat wij werkten met JavaScript en Node.js, sloten andere weer-API's beter aan op de technieken die wij al gebruikten.

**Documentatie is meer gericht op Python en data-analyse**

Tijdens mijn onderzoek zag ik dat veel voorbeelden in de documentatie van Meteostat geschreven zijn voor Python-gebruikers. Hierdoor moest ik meer zoeken naar informatie die bruikbaar was voor een JavaScript-project. Bij OpenWeatherMap en WeatherAPI vond ik sneller voorbeelden die direct toepasbaar waren binnen mijn eigen project.

**Voor mijn doel minder snel te implementeren**

Ik wilde een eenvoudige functie maken die actuele weersinformatie toont aan bezoekers van de website. Omdat Meteostat veel gericht is op historische weerdata en data-analyse, zou het meer tijd kosten om dit werkend te krijgen. Andere API's waren beter afgestemd op mijn doel en daardoor sneller te implementeren.

Meteostat is dus niet slecht, maar minder geschikt voor mijn project. Als ik onderzoek wilde doen naar weerdata uit het verleden, zou Meteostat interessant zijn. Voor een evenementenwebsite waarbij bezoekers snel actuele informatie willen zien, zijn OpenWeatherMap en WeatherAPI logischer.

### Vergelijkingstabel van me miro
<img width="862" height="263" alt="Scherm­afbeelding 2026-06-17 om 13 57 11" src="https://github.com/user-attachments/assets/6cb07ea9-fdb4-4ceb-a98a-20ef7b621a3b" />

### Conclusie
Na het vergelijken van verschillende weer-API's zou ik voor een evenementenwebsite waarschijnlijk kiezen voor OpenWeatherMap. Deze API biedt actuele weersinformatie en weersvoorspellingen, heeft uitgebreide documentatie en wordt veel gebruikt binnen JavaScript- en Node.js-projecten. Daardoor leek dit voor mij de meest geschikte optie om verder mee te werken.

Tijdens dit onderzoek heb ik niet alleen geleerd hoe verschillende weer-API's werken, maar ook hoe een API-key wordt gebruikt. Ik ontdekte dat externe diensten via een API-key kunnen controleren wie een aanvraag doet en hoeveel aanvragen er worden gebruikt. Ook heb ik geleerd dat API-keys veilig opgeslagen moeten worden, bijvoorbeeld in een .env bestand, zodat ze niet openbaar zichtbaar zijn in de broncode van een website.

Tijdens het onderzoek realiseerde ik mij echter dat een weer-API vooral bestaat uit het ophalen en tonen van externe data. Hoewel dit technisch interessant is, zou ik hiermee relatief weinig nieuwe backendvaardigheden ontwikkelen. Voor deze opdracht wilde ik juist meer leren over onderwerpen zoals databases, routes, formulieren en het verwerken van gebruikersinvoer.
Daarom heb ik uiteindelijk besloten om geen weer-API te bouwen, maar een Artists CMS te ontwikkelen. Met deze functionaliteit konden beheerders zelf artiesten toevoegen, aanpassen en verwijderen. Hierdoor moest ik werken met MongoDB, file uploads via Multer, routes en dynamische content op de website.

Terugkijkend denk ik dat dit de juiste keuze is geweest. Het Artists CMS sluit beter aan bij de website, omdat artiesten een belangrijk onderdeel zijn van een house-evenement. Daarnaast heeft deze keuze mij technisch meer uitgedaagd en meer leerervaring opgeleverd dan het implementeren van een weer-API. Hierdoor heb ik uiteindelijk meer kennis opgedaan van backend development dan wanneer ik alleen een weer-API had toegevoegd.

### Denken vanuit de gebruiker
Ik dacht ook na over de bezoekers van de website. Bezoekers willen snel kunnen zien welke artiesten optreden en willen direct een indruk krijgen van het evenement. Daarom ontstond het idee om artiesten niet alleen als tekst weer te geven, maar ook visueel door middel van foto's en interactieve hover-effecten. Op die manier wordt de artiestenpagina niet alleen informatief, maar ook aantrekkelijker om te gebruiken.
<img width="864" height="619" alt="Scherm­afbeelding 2026-03-31 om 15 01 40" src="https://github.com/user-attachments/assets/62f2f004-052e-4902-98e1-467937bdbe5a" />

Zo ontstond het idee voor een Artists CMS. Hiermee kunnen beheerders zelf artiesten toevoegen, aanpassen en verwijderen. Dit sloot beter aan bij de wensen van de opdrachtgever en bood meer uitdaging op het gebied van backend development. Hier leerde ik dat je soms je eerste idee moet loslaten om uiteindelijk tot een betere oplossing te komen.

### Technisch onderzoek 2: Uploadmethodes voor artiestenfoto's
Voor het Artists CMS moest ik een manier vinden om foto's van artiesten te uploaden en op te slaan. Omdat ik nog geen ervaring had met file uploads in Node.js, heb ik onderzocht welke oplossingen hiervoor beschikbaar zijn.

**Mijn onderzoeksvraag was:**
Welke methode is het meest geschikt voor het uploaden en opslaan van artiestenfoto's binnen een Node.js- en Express-project?

**Ik heb de volgende oplossingen onderzocht:**
* Multer
* Express-fileupload
* Cloudinary

**Bij het vergelijken heb ik gekeken naar:**
* gebruiksgemak
* documentatie
* opslag van bestanden
* schaalbaarheid
* geschiktheid voor ons project

### Multer
Multer is een middleware voor Express die speciaal is ontwikkeld voor het verwerken van bestanduploads (Multer, z.d.). Volgens de documentatie werkt Multer goed samen met Express-applicaties en HTML-formulieren voor bestandsuploads (Multer, z.d.).

Wanneer een gebruiker een afbeelding uploadt, kan Multer deze opslaan op de server en informatie over het bestand beschikbaar maken binnen de applicatie.

**Voordelen**
* speciaal ontwikkeld voor Express
* veel documentatie beschikbaar
* eenvoudig te implementeren
* veel controle over opslaglocaties en bestandsnamen
* veel gebruikt binnen Node.js-projecten

**Nadelen**

**Bestanden worden lokaal opgeslagen op de server**

Wanneer een gebruiker een afbeelding uploadt met Multer, wordt deze opgeslagen op de server waarop de website draait. Dit betekent dat alle afbeeldingen ruimte innemen op dezelfde server als de applicatie zelf. Voor een klein project is dit meestal geen probleem, maar bij grotere websites kan dit minder handig zijn omdat alle bestanden beheerd en geback-upt moeten worden.

**Opslagruimte kan snel toenemen bij veel uploads**

Bij iedere upload wordt een nieuw bestand opgeslagen. Wanneer er veel gebruikers zijn of wanneer er veel afbeeldingen worden geüpload, kan de opslagruimte van de server snel vol raken. Dit kan invloed hebben op de prestaties van de website en kan ervoor zorgen dat er extra opslag nodig is. Voor grote projecten wordt daarom vaak gekozen voor cloud-opslag zoals Cloudinary, zodat afbeeldingen niet op de eigen server hoeven te worden opgeslagen.

**Minder geschikt voor grote commerciële projecten**

Multer werkt goed voor kleine tot middelgrote projecten waarbij niet heel veel bestanden worden geüpload. Bij grote commerciële websites kunnen er echter duizenden afbeeldingen worden opgeslagen. Omdat Multer bestanden lokaal op de server bewaart, kan dit zorgen voor veel opslaggebruik en extra belasting van de server.Daarnaast biedt Multer zelf geen functies zoals automatische compressie/ optimalisatie van afbeeldingen. 

Voor mijn schoolproject was Multer een goede keuze omdat ik slechts een beperkt aantal artiestenfoto's hoefden op te slaan. Voor een professionele evenementenwebsite met veel gebruikers en uploads zou een cloud-oplossing waarschijnlijk beter schaalbaar zijn.

### Express-fileupload
Express-fileupload is een alternatief voor Multer waarmee bestanden geüpload kunnen worden via formulieren (express-fileupload, z.d.).
Deze oplossing is eenvoudiger op te zetten dan Multer en vereist minder configuratie. (express-fileupload, z.d.)

**Voordelen**
* eenvoudig te installeren
* snel werkend te krijgen
* minder configuratie nodig


**Nadelen**

**Minder uitgebreide mogelijkheden**

Express-fileupload is vooral bedoeld om snel bestanden te kunnen uploaden. Het biedt minder ingebouwde functies dan Multer. Bij complexere situaties, zoals het automatisch hernoemen van bestanden of het opslaan van verschillende bestandstypen in aparte mappen, moet je vaak zelf extra code schrijven.

**Minder controle over uploads**

Met Multer kun je precies bepalen waar bestanden worden opgeslagen en hoe bestandsnamen worden opgebouwd. Bij Express-fileupload zijn deze mogelijkheden beperkter. Hierdoor heb je als ontwikkelaar minder controle over hoe uploads worden verwerkt en opgeslagen.

**Minder geschikt voor complexere projecten**

Voor eenvoudige uploadfuncties werkt Express-fileupload prima. Wanneer een project groter wordt en bijvoorbeeld meerdere soorten bestanden, validatie of speciale opslagregels nodig heeft, wordt het lastiger om alles overzichtelijk te houden. In zulke situaties biedt Multer vaak meer mogelijkheden en flexibiliteit.


### Cloudinary
Cloudinary werkt anders dan Multer en Express-fileupload. In plaats van bestanden lokaal op te slaan, worden afbeeldingen opgeslagen in de cloud (Cloudinary, z.d.).

Hierdoor hoeft de eigen server geen afbeeldingen op te slaan en worden afbeeldingen automatisch geoptimaliseerd (Cloudinary, z.d.).

**Voordelen**
* afbeeldingen worden extern opgeslagen
* minder belasting voor de server
* automatische compressie van afbeeldingen
* betere prestaties bij veel bezoekers
* goed schaalbaar voor grotere projecten

**Nadelen**

**Afhankelijk van een externe dienst**

Wanneer je Cloudinary gebruikt, worden afbeeldingen opgeslagen op de servers van Cloudinary in plaats van op je eigen server. Hierdoor ben je afhankelijk van een externe partij. Als Cloudinary een storing heeft of hun voorwaarden verandert, kan dit invloed hebben op jouw website. Je hebt minder controle dan wanneer je bestanden zelf beheert.

**Ingewikkelder om op te zetten**

Cloudinary vereist meer configuratie dan bijvoorbeeld Multer. Je moet een account aanmaken, API-sleutels instellen en een koppeling maken tussen je applicatie en Cloudinary. Voor een klein schoolproject kost dit meer tijd en moeite dan een lokale uploadoplossing.

**Sommige functies zijn betaald**

Cloudinary biedt een gratis versie, maar bepaalde functies zijn alleen beschikbaar in betaalde abonnementen. Denk bijvoorbeeld aan extra opslagruimte, meer bandbreedte of geavanceerde optimalisaties. Hierdoor kunnen de kosten oplopen wanneer een website veel afbeeldingen gebruikt.

**Internetverbinding nodig om bestanden op te halen**

Omdat afbeeldingen niet op de eigen server staan, moet de website deze ophalen via internet. Als er problemen zijn met de internetverbinding of de Cloudinary-servers, kunnen afbeeldingen mogelijk niet geladen worden. Bij lokale opslag staan de bestanden direct op de server van de website zelf.

### Wat is cloud-opslag?
Cloud-opslag betekent dat bestanden niet worden opgeslagen op je eigen server, maar op de servers van een externe dienst, zoals Cloudinary (Cloudinary, z.d.).

Bij lokale opslag worden afbeeldingen bijvoorbeeld opgeslagen in een map binnen het project:

public/

       uploads/

               artists/

                       afbeelding.jpg


Bij cloud-opslag wordt de afbeelding eerst geüpload naar een externe dienst. Die dienst bewaart het bestand en geeft een link terug. Die link sla je vervolgens op in je database.

Website

   ↓

Cloudinary

   ↓

Afbeelding opgeslagen

   ↓

Link terug naar website

Het voordeel hiervan is dat je eigen server minder opslagruimte nodig heeft en minder belast wordt. Daarnaast kunnen diensten zoals Cloudinary afbeeldingen automatisch verkleinen en optimaliseren, waardoor pagina's sneller laden.

Het nadeel is dat je afhankelijk wordt van een externe partij. Als die dienst een storing heeft of zijn voorwaarden verandert, kan dit invloed hebben op jouw website.

Voor mijn schoolproject was cloud-opslag niet noodzakelijk, omdat ik maar een beperkt aantal artiestenfoto's had. Daarom was lokale opslag met Multer voldoende. Voor een grotere commerciële website zou cloud-opslag wel interessant zijn vanwege de betere schaalbaarheid en prestaties.

### Vergelijkingstabel van me Miro
<img width="894" height="232" alt="Scherm­afbeelding 2026-06-17 om 13 43 29" src="https://github.com/user-attachments/assets/7f257fb2-f912-4f9c-bb2b-819f50423ed7" />

### Conclusie
Na het vergelijken van de verschillende oplossingen heb ik besloten om voor dit project Multer te gebruiken. De belangrijkste reden hiervoor was dat Multer goed samenwerkt met Express, veel documentatie heeft en relatief eenvoudig te implementeren is. Voor een schoolproject met een beperkt aantal uploads bood Multer alles wat nodig was.

Tijdens het bouwen van het Artists CMS heb ik Multer gebruikt om foto's op te slaan in de map public/uploads/artists. Daarnaast heb ik ervoor gezorgd dat iedere afbeelding een unieke bestandsnaam krijgt, zodat bestanden elkaar niet kunnen overschrijven.

Door dit onderzoek realiseerde ik mij ook dat lokale opslag niet altijd de beste oplossing is. Wanneer deze website in de toekomst verder ontwikkeld wordt en veel meer artiesten, evenementen en bezoekers krijgt, zou ik waarschijnlijk kiezen voor een oplossing zoals Cloudinary. Hierdoor worden afbeeldingen automatisch geoptimaliseerd en opgeslagen buiten de eigen server, wat beter schaalbaar is voor grotere projecten. Voor een schoolproject met een beperkt aantal artiestenfoto's vond ik de extra configuratie van Cloudinary niet nodig. Daarom heb ik gekozen voor Multer. Voor een grotere commerciële website zou Cloudinary echter interessant zijn vanwege de betere schaalbaarheid, automatische optimalisatie en lagere belasting van de server.

Door dit onderzoek heb ik geleerd welke mogelijkheden er bestaan voor file uploads binnen Node.js en welke afwegingen ontwikkelaars moeten maken tussen eenvoud, prestaties en schaalbaarheid.

### Bewijslast
### 1. Multer configuratie (storage en filename)
<img width="574" height="259" alt="Scherm­afbeelding 2026-06-17 om 12 29 17" src="https://github.com/user-attachments/assets/f5cdaac0-d9cb-4ca9-9b88-7c132eabd656" />

**Beschrijving:**
Voor het uploaden van artiestenfoto's heb ik gebruikgemaakt van Multer. In deze configuratie stel ik in waar de bestanden worden opgeslagen en hoe de bestandsnaam wordt aangemaakt.

Met destination worden alle uploads opgeslagen in de map:
public/uploads/artists/

Met filename krijgt iedere upload een unieke naam op basis van de huidige tijd (Date.now()) en een willekeurig nummer (Math.random()).
Hierdoor voorkom ik dat bestanden elkaar overschrijven wanneer twee afbeeldingen dezelfde naam hebben.

Deze configuratie vormt de basis van het Artists CMS, omdat gebruikers hierdoor veilig foto's kunnen uploaden die vervolgens gekoppeld worden aan een artiest in de database.

### 2. Upload route
<img width="524" height="442" alt="Scherm­afbeelding 2026-06-17 om 12 32 04" src="https://github.com/user-attachments/assets/80c2abfc-b839-48eb-939c-9f38ed4ce35f" />

**Beschrijving:**

In deze route wordt een nieuwe artiest toegevoegd aan de database. De upload van de afbeelding wordt verwerkt met `upload.single("photo")`, waardoor Multer eerst de afbeelding opslaat voordat de overige gegevens worden verwerkt.

Vervolgens controleert de applicatie of zowel een naam als een afbeelding zijn ingevuld. Als één van deze gegevens ontbreekt, krijgt de gebruiker een foutmelding.

Wanneer alles correct is ingevuld, wordt een nieuw document toegevoegd aan de MongoDB-database. Hierbij worden de naam van de artiest, het pad naar de geüploade afbeelding en de aanmaakdatum opgeslagen.

Het pad naar de afbeelding wordt opgeslagen in het veld `photoPath`. Hierdoor kan de afbeelding later automatisch worden opgehaald en weergegeven op de artiestenpagina.

Deze route vormt een belangrijk onderdeel van het Artists CMS, omdat hier de koppeling wordt gemaakt tussen de uploadfunctie van Multer en de opslag van gegevens in MongoDB.


### 3. Map public/uploads/artists
<img width="298" height="668" alt="Scherm­afbeelding 2026-06-17 om 12 21 45" src="https://github.com/user-attachments/assets/a1f8b927-2fc6-41ea-a71c-edecc7b3c68f" />

**Beschrijving:**
In deze afbeelding is te zien dat de artiestenfoto's worden opgeslagen in de map public/uploads/artists. Ook is zichtbaar dat iedere afbeelding een unieke bestandsnaam heeft gekregen. Dit bevestigt dat de Multer-configuratie correct werkt en voorkomt dat bestanden met dezelfde naam elkaar overschrijven.

### Conclusie van de oriëntatiefase
Door deze onderzoeken heb ik geleerd hoe belangrijk het is om niet direct voor de eerste oplossing te kiezen. Door verschillende API's en uploadmethodes met elkaar te vergelijken, kreeg ik een beter beeld van de mogelijkheden en de voor- en nadelen van iedere oplossing. Deze onderzoeken hebben uiteindelijk richting gegeven aan mijn ontwerpkeuzes. Hierdoor kwam ik uit bij het Artists CMS en de keuze voor Multer als uploadmethode.

## 2. Conceptualiseren & Verbeelden
### Wireframes en prototype maken
Voordat we begonnen met coderen hebben we eerst een Hi-Fi prototype gemaakt in Figma. Ik heb hier actief aan meegewerkt. Dit hielp ons enorm, omdat we eerst konden zien hoe de website eruit zou gaan zien voordat we code gingen schrijven.
**Ik werkte mee aan onder andere:**
* FAQ pagina
* Huisregels pagina
* Artiesten pagina
* Contact pagina
* Pre-register pagina
* Event detail pagina
* Huisstijlblad

We maakten ook een huisstijlblad met kleuren, fonts en stijlafspraken. Hierdoor bleef de website overal hetzelfde aanvoelen en kreeg het project een duidelijke identiteit.

<img width="641" height="480" alt="Scherm­afbeelding 2026-03-31 om 15 03 30" src="https://github.com/user-attachments/assets/ca5f52b5-797b-4053-a9be-31e00236e65b" />

**Door eerst te ontwerpen wisten we:**
* hoe de navigatie werkte
* welke pagina’s iedereen ging bouwen
* hoe de website eruit moest zien

Dit maakte het coderen later veel overzichtelijker en voorkwam dat we dingen dubbel of verkeerd zouden bouwen.

### Idee voor de artiestenfeature
**Tijdens het ontwerpen bedacht ik dat het vet zou zijn als:**
* je artiesten in het CMS kan toevoegen
* je daar een foto bij uploadt
* die foto verschijnt wanneer je over de naam hovert

Hier ontstond voor mij voor het eerst de koppeling tussen design en backend. Het begon als een ontwerpidee in Figma, maar werd later een echte interactieve functionaliteit op de website.

### Redesigns maken
Samen met Finn heb ik later twee redesigns gemaakt om te onderzoeken of het ontwerp visueel sterker kon worden.
We vonden dat het oorspronkelijke design nog iets te rustig was en niet helemaal de energie van een house-event uitstraalde. Daarom hebben we nieuwe varianten ontworpen waarin we experimenteerden met stijl en sfeer.

**Kleuren**
Eerst kozen we rood/oranje tinten om warmte en energie uit te stralen. Later voegden we meer wit- en beige tinten toe zodat het ontwerp rustiger en overzichtelijker werd.

**Lettertype**
We kozen een speelser en opvallender font zodat de website minder standaard aanvoelde en beter bij het evenement paste.

**Layout en indeling**
Elementen werden duidelijker geplaatst zodat informatie sneller scanbaar werd voor de gebruiker.

<img width="1000" height="auto" alt="Scherm­afbeelding 2026-04-06 om 20 39 22" src="https://github.com/user-attachments/assets/3546ea73-0d3f-43ef-bf8e-f137e5a1eb3f" />


Uiteindelijk hebben we besloten deze redesigns nog niet door te voeren, omdat dit te veel tijd zou kosten binnen de planning van het project. Wel hebben we afgesproken dat deze ideeën later nog gebruikt kunnen worden.

**Door dit proces heb ik geleerd dat:**
* ontwerpen niet meteen perfect hoeft te zijn
* itereren een normaal onderdeel van design is
* planning soms bepaalt welke ideeën je wel of niet uitvoert

### Backend Artists CMS
Dit was mijn grootste onderdeel binnen het project.
Ik heb een systeem gebouwd waarmee je artiesten kan beheren via het CMS.

**Je kan:**
* artiest toevoegen
* artiest aanpassen
* artiest verwijderen
* elke artiest heeft een naam en een foto
* foto uploaden via Multer

Voor het uploaden van foto’s gebruikte ik Multer, waardoor bestanden via een formulier naar de server gestuurd kunnen worden.
<img width="716" height="486" alt="Scherm­afbeelding 2026-03-31 om 15 16 43" src="https://github.com/user-attachments/assets/5c1e056a-3eb8-47a9-be72-98ecb93ab0dd" />

**Wat er gebeurt**
* de foto wordt opgeslagen in public/uploads/artists/
* elke upload krijgt een unieke naam
* het pad naar de foto wordt opgeslagen in MongoDB
* Als je een artiest bewerkt hoef je niet verplicht een nieuwe foto te uploaden. De oude afbeelding blijft dan gewoon bestaan.

<img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 04 19" src="https://github.com/user-attachments/assets/6e678260-bfce-4507-b97e-4b0004e3467b" /> <img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 04 57" src="https://github.com/user-attachments/assets/12c09b68-23b9-4b06-a746-e44562060f7e" />

Hier merkte ik voor het eerst echt hoe een idee uit het ontwerp veranderde in een werkende backend functionaliteit.

### Routes maken
**In artists.js heb ik routes gemaakt voor:**
* artiesten ophalen
* nieuwe artiest aanmaken
* artiest bewerken
* artiest verwijderen

<img width="594" height="249" alt="Scherm­afbeelding 2026-04-06 om 22 03 44" src="https://github.com/user-attachments/assets/18739f2f-5d0a-4a95-9b74-49a5ac6b312a" />
<img width="566" height="554" alt="Scherm­afbeelding 2026-04-06 om 22 03 33" src="https://github.com/user-attachments/assets/90bf40cc-73dd-4437-b784-e60b14e6f141" />
<img width="499" height="391" alt="Scherm­afbeelding 2026-04-06 om 22 03 20" src="https://github.com/user-attachments/assets/7ebaee75-c4e4-49e6-a578-902ab68ca449" />
<img width="530" height="428" alt="Scherm­afbeelding 2026-04-06 om 22 03 09" src="https://github.com/user-attachments/assets/f762dcd4-fc67-4f01-aca5-46adb47f072d" />
<img width="667" height="568" alt="Scherm­afbeelding 2026-04-06 om 22 02 59" src="https://github.com/user-attachments/assets/198349ff-75c5-4098-9bf4-7bf4b6840eed" />

Hiervoor gebruikte ik ObjectId, zodat MongoDB wist welke artiest aangepast moest worden.
Toen dit werkte voelde het voor mij alsof ik voor het eerst een complete backend feature had gebouwd.

### Dynamische artiestenpagina
Daarna heb ik de artiestenpagina gekoppeld aan de database.
De namen stonden niet meer hardcoded in HTML maar werden automatisch opgehaald.

**De layout:**
* 5 artiesten per rij
* puntjes tussen namen
* afwisselende kleuren
* Dit heb ik gemaakt met een forEach loop en index % 5.

<img width="685" height="490" alt="Scherm­afbeelding 2026-03-31 om 15 06 43" src="https://github.com/user-attachments/assets/331ddb6a-d19e-44ac-b0c1-3c392a76bed1" /> <img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 05 45" src="https://github.com/user-attachments/assets/a920a109-7316-46a0-a0a9-a920150fc7b6" />

### Hover effect en animatie
Het leukste gedeelte vond ik het hover effect.

**Wanneer je over een artiestnaam gaat:**
* verschijnt de artiestfoto bij je muis
* volgt de foto je cursor
* komt de afbeelding soepel in beeld

Ik gebruikte hiervoor requestAnimationFrame zodat de beweging vloeiend aanvoelt.

**Daarnaast zorgde ik ervoor dat:**
* de actieve artiest wit wordt
* andere namen achter de foto verdwijnen
* alles correct zichtbaar blijft met z-index

Dit was technisch best lastig, maar uiteindelijk werkte het precies zoals ik het voor ogen had.

<img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 07 41" src="https://github.com/user-attachments/assets/0804d115-82aa-448e-8839-8f0824317963" />

## 3. Prototypen & Uitwerken
### Van prototype naar code
Na het afronden van het prototype zijn we begonnen met het bouwen van de website. Ik heb meerdere frontendpagina’s ontwikkeld op basis van het Figma ontwerp.
In het begin gebeurde het dat ik een pagina bouwde die Tin ook al had gemaakt. Omdat hij die les niet aanwezig was, hadden we dit niet goed afgestemd. Hierdoor deden we dubbel werk.
Daarna hebben we afgesproken dat iedereen zijn naam boven een Figma-pagina zette. Hierdoor werd meteen duidelijk wie verantwoordelijk was voor welke pagina.
Dit leerde mij hoe belangrijk duidelijke taakverdeling is binnen een team.

### Werken met partials en debuggen
Tijdens het bouwen werkten we met partials voor de header en footer, zodat deze onderdelen centraal beheerd konden worden.

<img width="592" height="264" alt="Scherm­afbeelding 2026-04-06 om 21 39 51" src="https://github.com/user-attachments/assets/0a9a66f3-2854-4cad-837e-5f9a4ec7b113" />
<img width="620" height="616" alt="Scherm­afbeelding 2026-04-06 om 21 39 43" src="https://github.com/user-attachments/assets/d815d279-0985-4dd7-a542-dc10b8913641" />
<img width="611" height="86" alt="Scherm­afbeelding 2026-04-06 om 21 39 30" src="https://github.com/user-attachments/assets/95e9bc5f-22ca-4e23-b368-b86670283174" />
<img width="582" height="130" alt="Scherm­afbeelding 2026-04-06 om 21 39 24" src="https://github.com/user-attachments/assets/e2985323-66e4-43db-824d-efb4aee812fc" />
<img width="292" height="115" alt="Scherm­afbeelding 2026-04-06 om 21 39 17" src="https://github.com/user-attachments/assets/7450220d-649b-40d3-bbfa-502875b3cfe8" />

Bij het ontwikkelen van de pre-register pagina liep ik tegen een probleem aan waarbij de hamburgerbutton niet zichtbaar was. Omdat mijn teamgenoten niet aanwezig waren, heb ik hulp gevraagd aan Ivo.
Samen onderzochten we het probleem via de browser inspector. Daar zagen we dat de button wel bestond, maar verborgen werd door CSS.
Door stap voor stap CSS uit te commenten ontdekte ik uiteindelijk dat een margin-bottom van een andere button de layout verschoof, waardoor de header buiten beeld kwam.
Ik loste dit op door een aparte class te maken zodat de styling alleen op de juiste button werd toegepast.

**Hierdoor leerde ik:**
* gestructureerd debuggen
* developer tools gebruiken
* layoutproblemen analyseren

## 4. Evalueren
### Technisch testen
Tijdens het ontwikkelen van het Artists CMS heb ik regelmatig getest of alle onderdelen goed bleven werken. Mijn feature bestond uit meerdere onderdelen die met elkaar verbonden waren: het CMS, de database, de uploadfunctie en de artiestenpagina op de website. Daarom controleerde ik na iedere wijziging of alles nog correct werkte.

**Ik testte onder andere of:**
* een artiest toegevoegd kon worden met een foto;
* een artiest aangepast kon worden zonder een nieuwe foto te uploaden;
* een artiest verwijderd kon worden;
* afbeeldingen correct werden opgeslagen in de uploads-map;
* gegevens goed werden opgeslagen in MongoDB;
* nieuwe artiesten automatisch zichtbaar werden op de website.

Door dit regelmatig te controleren ontdekte ik fouten snel en voorkwam ik dat problemen zich verder door het project verspreidden.

### Gebruikersevaluatie
Naast het technisch testen wilde ik ook weten hoe andere gebruikers mijn artiestenpagina ervaarden. Daarom heb ik mijn feature laten bekijken door drie mensen van de doelgroep: Sophia van Doornik, Nikki Rosenboom (CMD Student) & Nadine Luycks (CMD Student).

Ik heb bewust gekozen voor mensen die binnen de doelgroep van een house-evenement vallen, want ze gaan zelf ook redelijk vaak naar festivals. Zo konden ze goed naar de gebruikerservaring kijken.
Ik gaf de testers geen uitleg over de werking van de pagina. Hierdoor kon ik observeren of de functionaliteit ook zonder uitleg duidelijk was.

De testers kregen de volgende opdrachten:
* Bekijk de artiestenpagina.
* Zoek uit welke artiesten optreden.
* Beweeg over verschillende artiestennamen.
* Vertel wat je opvalt.
* Geef aan wat goed werkt en wat beter kan.
* Tijdens deze test noteerde ik hun opmerkingen.

### Resultaten van de test met Sophia van Doornik
Sophia van Doornik heeft de artiestenpagina getest zonder dat ik vooraf uitleg gaf over de werking van de feature. Ik wilde namelijk zien of de pagina ook voor nieuwe gebruikers duidelijk en intuïtief was.
Als eerste keek Sophia naar de lijst met artiestennamen. Ze gaf aan dat de pagina er overzichtelijk uitzag en dat de namen direct de aandacht trokken door de grote typografie en de manier waarop ze waren geplaatst. Volgens haar paste dit goed bij de uitstraling van een house-evenement.

Tijdens het bekijken van de pagina ontdekte ze het hover-effect. Toen ze met haar muis over een artiestennaam bewoog, verscheen automatisch een afbeelding van de artiest die de cursor volgde. Sophia gaf aan dat dit haar positief verraste, omdat ze dit niet verwachtte op basis van de eerste indruk van de pagina.

Volgens haar zorgde het effect ervoor dat de artiestenpagina veel levendiger aanvoelde dan een standaard overzicht van namen. Ze gaf aan dat bezoekers hierdoor sneller geneigd zijn om verschillende artiesten te bekijken en langer op de pagina blijven hangen.
Daarnaast vond ze het prettig dat de afbeelding soepel verscheen en de beweging van de cursor volgde. Hierdoor voelde de interactie volgens haar modern en professioneel aan.

Tijdens het testen merkte Sophia ook enkele verbeterpunten op. Ze gaf aan dat niet direct zichtbaar is dat de artiestennamen interactief zijn. Pas nadat ze toevallig met haar muis over een naam bewoog, ontdekte ze het effect. Volgens haar zou een kleine visuele aanwijzing gebruikers kunnen helpen om sneller te begrijpen dat er meer gebeurt wanneer je over een artiest beweegt.

Ook gaf ze aan dat afbeeldingen vrij groot in beeld verschijnen. Hierdoor wordt de aandacht volledig naar de afbeelding getrokken, terwijl de rest van de pagina tijdelijk minder zichtbaar wordt. Een iets kleinere afbeelding zou volgens haar voor meer balans zorgen.

### Belangrijkste feedback van Sophia
**Positief**
* Het hover-effect maakt de pagina aantrekkelijker en interactiever.
* De artiestenpagina voelt professioneler aan dan een standaard lijst met namen.
* De animatie verloopt vloeiend en reageert prettig op de beweging van de cursor.
* De uitstraling past goed bij een house-evenement.

**Verbeterpunten**
* Het is niet direct duidelijk dat de artiestennamen interactief zijn.
* Sommige afbeeldingen mogen iets kleiner worden weergegeven.
* Op mobiele apparaten gaat een deel van de ervaring verloren omdat daar geen hover-effect beschikbaar is dus denk hier in het vervolg over na.

### Mijn conclusie
De feedback van Sophia bevestigde dat het hover-effect een sterke toevoeging is aan de artiestenpagina. Tegelijkertijd liet de test zien dat nieuwe gebruikers niet altijd direct begrijpen dat de artiestennamen interactief zijn. De opmerkingen over de grootte van de afbeeldingen en de mobiele ervaring neem ik mee als verbeterpunten voor een toekomstige versie van de website. Omdat het project zich inmiddels in de afrondende fase bevindt, was het niet meer haalbaar om deze wijzigingen nog volledig door te voeren voor de eindoplevering.

### Resultaten van de test met Nikki Rosenboom
Nikki Rosenboom heeft de artiestenpagina getest om feedback te geven op de gebruiksvriendelijkheid en uitstraling van de feature. Tijdens de test vroeg ik haar om zelfstandig door de pagina te navigeren en haar eerste indrukken te delen.

Nikki gaf aan dat de pagina direct overzichtelijk aanvoelde. Volgens haar was het makkelijk om snel door de lijst met artiesten heen te kijken. Ze vond het prettig dat de artiestennamen veel ruimte kregen, waardoor de pagina niet druk of rommelig oogde.

Toen ze het hover-effect ontdekte, gaf ze aan dat dit goed aansloot bij de sfeer van een house-evenement. De combinatie van grote artiestennamen en bewegende afbeeldingen maakte de pagina volgens haar dynamischer dan veel andere evenementenwebsites die zij eerder had gezien.

Wat Nikki vooral positief vond, was dat de artiestenfoto's direct meer herkenning geven. Ze gaf aan dat bezoekers vaak eerder een gezicht herkennen dan alleen een naam. Hierdoor kan de pagina volgens haar beter de aandacht vasthouden van gebruikers die nog niet alle artiesten kennen.

Tijdens het testen merkte Nikki ook enkele verbeterpunten op. Ze gaf aan dat wanneer je snel met de muis over meerdere artiestennamen beweegt, er veel beweging op het scherm ontstaat. Hierdoor kan het voor sommige gebruikers iets druk aanvoelen.

Daarnaast gaf ze aan dat zij graag meer informatie over een artiest zou willen zien wanneer ze geïnteresseerd raakt door de afbeelding. Op dit moment ziet een gebruiker alleen de naam en de foto. Volgens Nikki zou een korte beschrijving, muziekgenre of link naar een artiestenpagina de ervaring nog completer maken.

### Belangrijkste feedback van Nikki

**Positief**

* Overzichtelijke opbouw van de artiestenpagina.
* Foto's zorgen voor meer herkenning van artiesten.
* De interactieve elementen passen goed bij de sfeer van een house-evenement.
* De pagina voelt dynamisch en modern aan.

**Verbeterpunten**

* Bij snel bewegen van de muis kan de pagina wat druk aanvoelen.
* Extra informatie over artiesten zou een waardevolle toevoeging zijn.
* Gebruikers kunnen nog meer uit de artiestenpagina halen als er vervolgacties mogelijk zijn.

### Mijn conclusie

De feedback van Nikki liet zien dat de basis van de artiestenpagina goed werkt en aansluit bij de doelgroep. Vooral de combinatie van artiestennamen en afbeeldingen werd positief ontvangen. Haar opmerkingen maakten mij er wel van bewust dat gebruikers soms behoefte hebben aan extra context of informatie. Voor een toekomstige versie van de website zou ik daarom onderzoeken of artiesten gekoppeld kunnen worden aan een detailpagina met meer informatie over hun muziek, achtergrond en optreden tijdens het evenement.


### Resultaten van de test met Nadine Luycks
Nadine Luycks heeft de artiestenpagina getest met als doel feedback te geven op de gebruiksvriendelijkheid en de werking van de interactieve onderdelen. Tijdens de test liet ik haar zelfstandig door de pagina navigeren, zodat ik kon observeren hoe een nieuwe gebruiker de feature ervaart.

Als eerste viel het Nadine op dat de pagina overzichtelijk was opgebouwd. Ze gaf aan dat de artiestennamen duidelijk zichtbaar zijn en dat de opmaak goed past bij de uitstraling van een festival- of evenementenwebsite. Volgens haar zorgden de grote teksten ervoor dat je snel kunt zien welke artiesten optreden.

Toen Nadine het hover-effect ontdekte, reageerde ze enthousiast. Ze vond het een leuke toevoeging dat de artiestenfoto verschijnt wanneer je met de muis over een naam beweegt. Volgens haar voelt de pagina hierdoor minder statisch aan en wordt het bekijken van de line-up interessanter voor bezoekers.

Daarnaast gaf ze aan dat de foto's helpen om artiesten sneller te herkennen. Bij sommige artiesten kende ze de naam niet direct, maar door de afbeelding kreeg ze toch een beter beeld van wie het was. Hierdoor vond ze de pagina informatiever dan een standaard lijst met alleen namen.

Tijdens de test kwamen ook enkele verbeterpunten naar voren. Nadine merkte op dat sommige gebruikers mogelijk het hover-effect helemaal missen. Ze gaf aan dat een kleine aanwijzing of animatie bij het laden van de pagina gebruikers kan helpen om de interactieve functie sneller te ontdekken.

Ook gaf ze aan dat de pagina op desktop goed werkt, maar dat mobiele bezoekers een andere ervaring hebben omdat hover daar niet beschikbaar is. Volgens haar zou dan de feature een beetje wegvallen omdat de meeste mensen vaak tickets kopen op zo'n website via de telefoon dus ook Nadine zegt denk daar nog is goed over na.

### Belangrijkste feedback van Nadine

**Positief**

* Overzichtelijke en rustige indeling.
* De artiestenfoto's maken de pagina interessanter.
* Het hover-effect geeft de website een professionele uitstraling.
* De feature past goed bij de sfeer van een house-evenement.

**Verbeterpunten**

* Niet iedere gebruiker zal het hover-effect direct ontdekken.
* Een visuele aanwijzing zou de interactie duidelijker maken.
* Voor mobiele apparaten zou een alternatief voor hover ontwikkeld kunnen worden.

### Mijn conclusie

De feedback van Nadine bevestigde opnieuw dat het hover-effect een sterke toevoeging is aan de artiestenpagina. De combinatie van artiestennamen en afbeeldingen maakt de pagina aantrekkelijker en zorgt voor meer betrokkenheid bij de gebruiker. Tegelijkertijd liet de test zien dat de interactie nog duidelijker gemaakt kan worden voor nieuwe bezoekers. Ook de mobiele ervaring blijft een belangrijk aandachtspunt voor een toekomstige versie van de website. Omdat het project zich in de afrondende fase bevindt, heb ik deze verbeterpunten vastgelegd als aanbevelingen voor verdere ontwikkeling.

### Algemene analyse van de testresultaten

Na het uitvoeren van de drie gebruikerstesten heb ik alle feedback naast elkaar gelegd om te kijken welke opmerkingen meerdere keren terugkwamen. Hierdoor kon ik onderscheid maken tussen persoonlijke voorkeuren en verbeterpunten die door meerdere gebruikers werden genoemd.

Wat opviel was dat alle drie de testers positief waren over het hover-effect. Zij vonden dat de artiestenpagina hierdoor beter aansloot bij de sfeer van een house-evenement en minder statisch aanvoelde dan een standaard overzicht van artiestennamen. Ook werd meerdere keren genoemd dat de artiestenfoto's zorgen voor meer herkenning en gebruikers stimuleren om langer naar de line-up te kijken.

Daarnaast kwamen er een aantal verbeterpunten meerdere keren terug. Zowel Sophia als Nadine gaven aan dat niet direct duidelijk is dat de artiestennamen interactief zijn. Ook werd door meerdere testers genoemd dat mobiele gebruikers momenteel niet dezelfde ervaring hebben als desktopgebruikers omdat hover-functionaliteit daar niet beschikbaar is.

De resultaten laten zien dat de basis van de feature goed werkt, maar dat de gebruikerservaring nog verder verbeterd kan worden.

### Verwerking van de feedbacke feedback

Na het analyseren van de feedback heb ik gekeken welke verbeteringen haalbaar waren binnen de resterende projecttijd. Omdat het project zich op dat moment in de afrondende fase bevond, was het niet meer realistisch om grote wijzigingen door te voeren zonder risico op nieuwe bugs of vertraging.

Daarom heb ik ervoor gekozen om de ontvangen feedback te documenteren en te gebruiken als aanbevelingen voor een toekomstige versie van de website.

De belangrijkste verbeterpunten die ik in een vervolgversie zou willen doorvoeren zijn:

* een visuele aanwijzing toevoegen zodat gebruikers sneller ontdekken dat artiestennamen interactief zijn;
* een mobiele versie ontwikkelen waarbij gebruikers kunnen tikken op een artiest om dezelfde ervaring te krijgen als bij hover op desktop;
* afbeeldingen automatisch schalen op basis van schermgrootte;
* extra informatie over artiesten toevoegen via een detailpagina of pop-up.

Hoewel deze verbeteringen niet meer binnen de planning van dit project pasten, hebben de gebruikerstesten wel duidelijk gemaakt welke onderdelen prioriteit zouden krijgen bij verdere ontwikkeling.

## Reflectie op het evaluatieproces

Voor dit project heb ik geleerd dat evalueren veel meer is dan controleren of code technisch werkt. In eerste instantie richtte ik mij vooral op het testen van functionaliteiten, zoals het toevoegen van artiesten, het uploaden van afbeeldingen en het ophalen van gegevens uit de database.

Door de feedback van echte gebruikers ontdekte ik echter dat een technisch werkende oplossing niet automatisch betekent dat de gebruikerservaring optimaal is. Gebruikers kijken op een andere manier naar een website dan een ontwikkelaar en merken vaak dingen op die je zelf over het hoofd ziet.

Deze evaluatie heeft mij geleerd dat gebruikerstesten eigenlijk al eerder in het ontwikkelproces uitgevoerd zouden moeten worden. Daardoor kunnen inzichten direct worden meegenomen tijdens het ontwerpen en bouwen van een feature.

In toekomstige projecten wil ik daarom vaker tussentijdse gebruikerstesten uitvoeren en feedback verzamelen voordat een functionaliteit volledig is afgerond. Hierdoor kunnen verbeteringen eerder worden doorgevoerd en sluit het eindproduct beter aan bij de behoeften van de gebruiker.

## 5. Samen Ontwerpen
### Samenwerking binnen het team
Tijdens dit project was samenwerken essentieel. Voor het coderen moesten we eerst een ontwerp hebben, en we hebben daar samen over nagedacht. We maakten het ontwerp in Figma, een handig systeem waar je met z’n vieren goed kan samenwerken. Het meeste contact verliep via WhatsApp, waarin we elkaar op de hoogte hielden, vragen stelden en problemen bespraken.

We zorgden ervoor dat iedereen wist wat hij of zij aan het doen was, zodat we niet in elkaars werk zaten. Soms was het even zoeken wie welke taak oppakte, maar dit werd steeds beter naarmate het project vorderde. Als iemand ergens niet uitkwam, hielpen we elkaar, waardoor we sneller verder konden en van elkaar leerden.

<img width="1000" height="auto" alt=" " src="https://github.com/user-attachments/assets/8262d9ad-efb0-4c91-bfa0-e86b3b7701af" />
(foto van alle deelnemers in onze gedeelde Figma)

### Wat ik heb geleerd:
* * Het belang van duidelijke communicatie binnen een team
* * Hoe je elkaar kunt helpen bij technische en ontwerpvragen
* * Hoe pull requests gebruikt kunnen worden om werk te bespreken en feedback te geven

### Reflectie op samenwerken
**Wat ging goed:**
* Duidelijke communicatie via WhatsApp en in Figma
* Elkaar helpen bij problemen
* Feedback geven en pull requests bespreken

### Wat kon beter:
* Duidelijkere taakverdeling vooraf
* Vaste momenten plannen om voortgang te bespreken

## 6. Professioneel & Georganiseerd Ontwerpen
Structuur en planning
Tijdens het project gebruikten we GitHub als centrale plek voor code en planning. Dit hielp ons om overzicht te houden en tegelijkertijd aan verschillende onderdelen te werken.

**We werkten met:**
* Branches om apart aan features te werken
* Pull requests om wijzigingen te controleren voordat ze samen werden gevoegd
* GitHub Projects om taken en voortgang bij te houden

**Het project verliep in duidelijke fases:**
* Oriëntatie – idee bepalen en functionaliteiten bedenken
* Ontwerp – wireframes en Hi-Fi prototype maken in Figma
* Uitwerking – frontend en backend bouwen
* Testen & verbeteren – bugs oplossen en functionaliteiten controleren

Belangrijke keuzes en resultaten werden vastgelegd in commits, pull requests en deze wiki, waardoor het ontwikkelproces achteraf goed terug te zien is.

**Wat ik heb geleerd:****
* Professioneel werken betekent niet alleen programmeren, maar ook plannen, structuur aanbrengen en documenteren
* Hoe GitHub effectief gebruikt kan worden voor codebeheer en planning
* Hoe projectfasen en taken inzichtelijk kunnen worden gemaakt

<img width="903" height="806" alt="Scherm­afbeelding 2026-04-06 om 20 48 12" src="https://github.com/user-attachments/assets/2d61a0be-fed3-4121-a15e-ed2a10f4876e" />

<img width="1136" height="702" alt="Scherm­afbeelding 2026-04-06 om 20 27 05" src="https://github.com/user-attachments/assets/d796ea54-288f-48a1-99ed-4826362dbda6" />

## 7. Onderzoekend & Vakkundig Ontwerpen
Tijdens dit project wilde ik niet alleen een werkende website bouwen, maar ook onderzoeken hoe ik de kwaliteit en gebruiksvriendelijkheid kon verbeteren. Omdat backend development voor mij nieuw was, heb ik regelmatig onderzoek gedaan naar technieken, standaarden en tools die helpen bij het maken van een professioneel product.

### Codekwaliteit met ESLint
Tijdens het programmeren maakten we gebruik van ESLint. Dit is een tool die automatisch controleert of code voldoet aan bepaalde programmeerstandaarden.

Door ESLint te gebruiken ontdekte ik fouten sneller, zoals ontbrekende puntkomma's, ongebruikte variabelen en onduidelijke code. Hierdoor bleef de code overzichtelijker en werd het makkelijker om samen te werken met andere teamleden.

**Wat ik hiervan heb geleerd**
* consistenter programmeren
* fouten eerder ontdekken
* beter leesbare code schrijven

<img width="711" height="806" alt="Scherm­afbeelding 2026-04-06 om 22 22 05" src="https://github.com/user-attachments/assets/263557bf-3c0f-4cdd-9d24-dcd14a6f53e9" />

### Onderzoek naar performance met Lighthouse

Tijdens het ontwikkelen van het Artists CMS ben ik gaan nadenken over de prestaties van de website. Mijn feature maakt gebruik van afbeeldingen die die ik via Multer upload. Omdat afbeeldingen vaak één van de grootste bestanden op een website zijn, wilde ik onderzoeken welke invloed dit heeft op de snelheid van de website.

Om dit te onderzoeken heb ik gebruik gemaakt van Lighthouse in Google Chrome Developer Tools.

Lighthouse is een analysetool van Google die websites controleert op verschillende onderdelen:

* Performance
* Accessibility
* Best Practices
* SEO

Deze onderdelen geven inzicht in hoe goed een website technisch presteert en waar verbeteringen mogelijk zijn.

### Waarom performance belangrijk is

Een snelle website zorgt voor een betere gebruikerservaring. Wanneer pagina's langzaam laden, kunnen bezoekers afhaken voordat de inhoud zichtbaar wordt.

Voor een evenementenwebsite is dit extra belangrijk, omdat bezoekers snel informatie willen vinden over artiesten, tickets en het evenement zelf.

Daarnaast houdt Google bij zoekresultaten ook rekening met de prestaties van een website. Een snelle website heeft daarom voordelen voor zowel gebruikers als vindbaarheid.

### Lighthouse resultaten

Na het uitvoeren van de Lighthouse-test kreeg ik verschillende scores te zien.

### Performance
De Performance-score laat zien hoe snel de website laadt en hoe snel een gebruiker er iets mee kan doen. Lighthouse meet dit aan de hand van een aantal onderdelen, zoals hoe snel de eerste inhoud zichtbaar is, hoe groot de bestanden zijn die geladen worden en hoeveel JavaScript er wordt uitgevoerd.
De pagina /artists scoorde een 77 op 100, wat valt in de categorie "needs improvement" (50–89). De website werkt, maar laadt nog niet zo snel als het zou kunnen.

<img width="1000" height="auto" alt="Scherm­afbeelding 2026-06-17 om 20 55 12" src="https://github.com/user-attachments/assets/8e258b2a-4c58-41c0-b4c0-4b4d7094899b" />

Lighthouse meet dit via een aantal onderdelen: 
* De First Contentful Paint was 0.8 seconden, dit is hoe snel de eerste inhoud op het scherm verschijnt. 
* De Speed Index was 1.0 seconde en de Cumulative Layout Shift was 0, wat betekent dat de pagina stabiel laadt zonder dat elementen verspringen. Dit zijn allemaal goede scores.

Twee onderdelen scoorden minder goed:
* De Largest Contentful Paint was 1.5 seconden, dit is hoe lang het duurt voordat het grootste element op de pagina zichtbaar is. 
* De Total Blocking Time was 390 milliseconden, wat betekent dat de pagina even niet reageert tijdens het laden.
<img width="1000" height="auto" alt="Scherm­afbeelding 2026-06-17 om 20 55 27" src="https://github.com/user-attachments/assets/d7f6454b-eef4-4862-90bf-47197c862f9f" />

Lighthouse gaf ook aan waar de meeste winst te behalen is. Het grootste probleem waren de afbeeldingen, met een mogelijke besparing van 879 KiB. Verder waren er render-blocking requests (520ms tijdwinst) en een font display probleem (160ms tijdwinst).
<img width="1000" height="auto" alt="Scherm­afbeelding 2026-06-17 om 20 55 39" src="https://github.com/user-attachments/assets/5797d00f-4570-4f5f-a6aa-b68bc0ffb080" />

De afbeeldingen hebben de grootste invloed op de score. Dit komt doordat ik Multer gebruik om afbeeldingen te uploaden. Multer slaat bestanden gewoon op zoals ze zijn, zonder ze te verkleinen of te optimaliseren. Daardoor worden grote afbeeldingen direct ingeladen, wat de pagina langzamer maakt.

### Largest Contentful Paint (LCP)
Een onderdeel dat Lighthouse meet is de Largest Contentful Paint (LCP). LCP laat zien hoe lang het duurt voordat het grootste zichtbare element op de pagina geladen is. Dit kan een grote afbeelding zijn, maar ook een banner of een groot tekstblok.

Voor de artiestenpagina is dit een belangrijk meetpunt, omdat elke artiest een eigen foto heeft. Hoe groter deze afbeeldingen zijn, hoe langer het duurt voordat de pagina volledig zichtbaar is.

Uit de Lighthouse-test kwam een LCP van 1.4 seconden. Dit valt net binnen de categorie "needs improvement". De ideale LCP is onder de 2.5 seconden, maar Google raadt aan om onder de 1.2 seconden te blijven voor een goede gebruikerservaring.

<img width="1000" height="auto" alt="Scherm­afbeelding 2026-06-17 om 21 16 58" src="https://github.com/user-attachments/assets/34fa0fa6-cedf-4738-bde2-2c093b563264" />

### Wat ik hiervan heb geleerd

Ik realiseerde mij dat een werkende uploadfunctie niet automatisch betekent dat een website ook optimaal presteert.

In een grotere productieomgeving zou ik daarom:

* maximale bestandsgroottes instellen;
* afbeeldingen automatisch comprimeren;
* moderne formaten zoals WebP gebruiken.

### Accessibility
Lighthouse controleert ook de toegankelijkheid van een website. Dit laat zien hoe goed de website te gebruiken is voor alle bezoekers, ook mensen die bijvoorbeeld een schermlezer gebruiken of moeite hebben met het lezen van tekst.

Lighthouse kijkt hierbij naar zaken zoals kleurcontrast, alternatieve teksten bij afbeeldingen, toetsenbordnavigatie en de leesbaarheid van tekst.

De artiestenpagina scoorde een 90 op 100, wat een groene score is. Dit betekent dat de toegankelijkheid over het algemeen goed is.
<img width="1000" height="auto" alt="Scherm­afbeelding 2026-06-17 om 21 39 18" src="https://github.com/user-attachments/assets/9e7efdf9-f08e-46c9-9c23-58569ea91ea5" />


Lighthouse gaf wel twee verbeterpunten aan. Het eerste punt is het kleurcontrast, de achtergrondkleur en tekstkleur hebben niet genoeg verschil, waardoor tekst voor sommige bezoekers moeilijker leesbaar kan zijn. Het tweede punt is dat sommige links geen duidelijke naam hebben, waardoor het voor schermlezers onduidelijk is waar een link naartoe gaat.

Tijdens dit project heb ik geprobeerd voldoende contrast te gebruiken tussen tekst en achtergrond. Ook heb ik gelet op een logische HTML-structuur met duidelijke koppen. De twee verbeterpunten die Lighthouse aangeeft zijn aandachtspunten voor een volgende versie van de website.

### Waarom dit belangrijk is

Niet iedere gebruiker ervaart een website op dezelfde manier. Een toegankelijke website zorgt ervoor dat meer mensen de informatie kunnen gebruiken.

Door rekening te houden met toegankelijkheid wordt de website gebruiksvriendelijker voor een grotere groep bezoekers.


### Best Practices
Lighthouse controleert ook een aantal technische best practices. Dit laat zien hoe professioneel en veilig de website technisch is opgebouwd. Lighthouse kijkt hierbij naar zaken zoals veilige verbindingen, correcte afbeeldingsformaten en moderne webstandaarden.
De artiestenpagina scoorde een 96 op 100, wat een groene score is en betekent dat de website technisch goed in elkaar zit.
<img width="1000" height="auto" alt="Scherm­afbeelding 2026-06-17 om 21 49 04" src="https://github.com/user-attachments/assets/2ce335cc-1382-4bbb-ab51-2a3fb12b755b" />

Lighthouse gaf één verbeterpunt aan onder User Experience: sommige afbeeldingen worden weergegeven met een verkeerde verhouding. Dit betekent dat een afbeelding breder of smaller wordt weergegeven dan de originele afmetingen, waardoor deze er uitgerekt of samengedrukt uitziet. Dit komt waarschijnlijk doordat de afbeeldingen die via het CMS worden geüpload verschillende afmetingen hebben en ik daar in de CSS nog geen vaste verhouding voor heb ingesteld.

Daarnaast toonde Lighthouse een aantal punten onder Trust and Safety, zoals het ontbreken van een CSP-policy en HSTS. Dit zijn beveiligingsmaatregelen die normaal gesproken op de server worden ingesteld. Omdat de website lokaal draait op localhost, zijn deze punten voor nu niet van toepassing.

### SEO
SEO staat voor Search Engine Optimization, oftewel zoekmachineoptimalisatie. Lighthouse controleert of de website voldoet aan de basisregels die zoekmachines zoals Google gebruiken om een pagina te begrijpen en te indexeren. Dit gaat bijvoorbeeld over paginatitels, meta descriptions, de structuur van koppen en mobiele bruikbaarheid.

De artiestenpagina scoorde een 91 op 100, wat een groene score is.
<img width="1000" height="auto" alt="Scherm­afbeelding 2026-06-17 om 22 05 37" src="https://github.com/user-attachments/assets/1589c671-1b32-49b2-bac9-cb28299b5c2d" />

Lighthouse gaf één verbeterpunt aan: de pagina heeft geen meta description. Een meta description is een korte omschrijving van de pagina die zoekmachines gebruiken om te bepalen wat de pagina inhoudt. Zonder deze omschrijving kan Google zelf een tekst kiezen, wat niet altijd de meest relevante beschrijving oplevert.

Hoewel SEO geen hoofdonderdeel was van mijn feature, laat dit resultaat zien dat kleine technische aanpassingen, zoals het toevoegen van een meta description, al een verschil kunnen maken in hoe goed een website gevonden wordt.


### Relatie met mijn Artists CMS

Het onderzoek naar performance heeft mij laten nadenken over de gevolgen van foto uploads.

Ik heb uiteindelijk gekozen voor Multer omdat dit eenvoudig te implementeren was binnen het project. Tijdens mijn onderzoek ontdekte ik echter dat grotere websites vaak gebruikmaken van cloud-oplossingen zoals Cloudinary.

**Cloudinary biedt voordelen zoals:**

* automatische compressie van afbeeldingen;
* automatische omzetting naar moderne bestandsformaten;
* minder belasting van de eigen server;
* betere prestaties bij grote hoeveelheden uploads.

Als deze website verder ontwikkeld zou worden tot een echt evenementenplatform, zou ik daarom waarschijnlijk overstappen op een cloud oplossing.

### Conclusie

Door Lighthouse te gebruiken heb ik geleerd dat professioneel ontwikkelen verder gaat dan het bouwen van een werkende functionaliteit. Ook prestaties, toegankelijkheid, onderhoudbaarheid en schaalbaarheid spelen een belangrijke rol.

Het onderzoek liet zien dat mijn huidige oplossing goed werkt voor een schoolproject, maar dat grotere websites aanvullende technieken gebruiken om prestaties verder te optimaliseren. Vooral het omgaan met afbeeldingen is daarbij een belangrijk aandachtspunt voor de toekomst.

### Onderzoek naar gebruiksvriendelijkheid
Naast de technische kant heb ik ook gekeken naar principes van gebruiksvriendelijkheid.

**Bij het ontwerpen van de artiestenpagina heb ik rekening gehouden met:**

* duidelijke structuur
* voldoende witruimte
* logische navigatie
* herkenbare interactieve elementen

Ik wilde dat bezoekers direct konden zien welke artiesten aanwezig zijn zonder eerst veel tekst te hoeven lezen.
Daarom heb ik gekozen voor een grote typografische weergave van de artiestennamen en een hover-effect waarbij direct een afbeelding verschijnt.

Hierdoor krijgt de gebruiker snel informatie en ontstaat tegelijkertijd een sterkere beleving van het evenement.

### Visuele hiërarchie
Tijdens het ontwerpen heb ik ook rekening gehouden met visuele hiërarchie.
Visuele hiërarchie betekent dat belangrijke informatie meer aandacht krijgt dan minder belangrijke informatie.

**Op de website heb ik dit toegepast door:**
* grote koppen te gebruiken voor belangrijke informatie
* duidelijke verschillen tussen titels en gewone tekst
* voldoende contrast tussen tekst en achtergrond
* artiestennamen centraal op de pagina te plaatsen

Hierdoor kunnen bezoekers sneller begrijpen waar de belangrijkste informatie staat.
<img width="1000" height="auto" alt="Scherm­afbeelding 2026-06-17 om 22 08 58" src="https://github.com/user-attachments/assets/3c2c51db-616c-451e-ad52-b7e192bd9600" />

### Wat ik heb geleerd
Door dit onderzoek heb ik geleerd dat professioneel ontwerpen verder gaat dan alleen iets werkend maken.

**Ik heb geleerd om na te denken over:**
* codekwaliteit
* performance
* gebruiksvriendelijkheid
* visuele hiërarchie
* schaalbaarheid van een systeem

Hierdoor kijk ik nu niet alleen naar hoe iets gebouwd wordt, maar ook naar hoe goed een oplossing werkt voor gebruikers en hoe toekomstbestendig deze is.


## Feedback teamgenoten

<img width="875" height="167" alt="Scherm­afbeelding 2026-04-06 om 20 11 34" src="https://github.com/user-attachments/assets/72f5bd0d-904c-4915-b36e-90f2346d793f" />

<img width="906" height="300" alt="Scherm­afbeelding 2026-04-06 om 20 11 26" src="https://github.com/user-attachments/assets/7e334403-4f07-4aa0-87ff-3188ef446c02" />

<img width="906" height="269" alt="Scherm­afbeelding 2026-04-06 om 20 19 55" src="https://github.com/user-attachments/assets/6868a8f2-75cc-405c-9f3d-2cdf6dc9062b" />


## Eindreflectie

Het project TECH was voor mij een waardevolle ervaring waarin ik veel heb geleerd over frontend en backend development, samenwerken in een team en het ontwerpen van een gebruiksvriendelijke website.

Tijdens dit project heb ik ontdekt hoe belangrijk het is om eerst een goed ontwerp en plan te maken voordat je begint met coderen. Door samen wireframes en een Hi-Fi prototype te ontwikkelen, kregen we een duidelijk beeld van de website en voorkwamen we onnodig dubbel werk. Het koppelen van ontwerp aan techniek was voor mij een belangrijk leerpunt. Vooral bij het Artists CMS zag ik hoe een idee uit Figma uiteindelijk kon uitgroeien tot een werkende functionaliteit binnen de website.

Technisch gezien heb ik veel geleerd over backend development. Voor dit project had ik nog weinig ervaring met onderwerpen zoals MongoDB, Multer en het bouwen van dynamische routes. Door het ontwikkelen van het Artists CMS heb ik geleerd hoe frontend, backend en database met elkaar samenwerken. Ook het hover-effect op de artiestenpagina was een interessante uitdaging, omdat ik hierbij werkte met animaties, JavaScript en interactieve gebruikerservaringen.

Daarnaast heb ik veel geleerd over het oplossen van technische problemen. Door gebruik te maken van developer tools en gestructureerd te debuggen kon ik fouten beter analyseren en oplossen. Hierdoor ben ik zelfstandiger geworden tijdens het ontwikkelen.

Op het gebied van samenwerking heb ik ervaren hoe belangrijk communicatie binnen een project is. Door regelmatig contact te hebben via WhatsApp, samen te werken in Figma en gebruik te maken van GitHub, konden we elkaar helpen en bleef het project overzichtelijk. Ik heb geleerd hoe belangrijk het is om duidelijke afspraken te maken over taken en verantwoordelijkheden.

Na het inleveren van mijn eerste versie van de wiki kreeg ik feedback op de competenties Oriënteren & Begrijpen, Evalueren en Onderzoekend & Vakkundig Ontwerpen. Vervolgens heb ik deze feedback ook 1 op 1 besproken met Sonja. Tijdens dat gesprek werd duidelijk dat ik bepaalde onderdelen wel had uitgevoerd, maar deze onvoldoende had onderbouwd en beschreven in mijn wiki. En ik nog wat onderdelen misten zoals een technisch onderzoek naar Multer & andere mogelijkheden om afbeeldingen op te slaan voor mijn feature.

Bij Oriënteren & Begrijpen miste bijvoorbeeld technisch onderzoek naar mogelijke oplossingen. Daarom heb ik aanvullend onderzoek gedaan naar verschillende weer-API's en uploadmethodes voor afbeeldingen, waarbij ik de voor- en nadelen met elkaar heb vergeleken en mijn keuzes beter heb onderbouwd.

Bij Evalueren werd duidelijk dat ik vooral had beschreven hoe ik mijn eigen code testte, terwijl evalueren ook draait om het verzamelen van feedback van anderen. Daarom heb ik gebruikerstesten uitgevoerd met verschillende personen en de resultaten geanalyseerd. Hierdoor kreeg ik nieuwe inzichten in de gebruiksvriendelijkheid van mijn feature.

Bij Onderzoekend & Vakkundig Ontwerpen heb ik aanvullend onderzoek gedaan naar codekwaliteit, performance en gebruiksvriendelijkheid. Hiervoor heb ik onder andere gekeken naar ESLint, visuele hiërarchie en Lighthouse-resultaten om de kwaliteit van de website beter te kunnen beoordelen.

Achteraf begrijp ik goed waarom deze drie competenties in mijn eerste versie nog niet voldoende waren uitgewerkt. Ik was vooral gefocust op het bouwen van de website en minder op het onderbouwen van mijn keuzes en onderzoek. Door de feedback van mijn docent serieus te nemen en de competenties verder uit te werken, heb ik een beter beeld gekregen van wat er verwacht wordt binnen het ontwerpproces.

Voor me 2e feedback ronde kreeg ik als feedback dat ik me wiki nog in de wij vorm had geschreven en dat dat inderdaad niet klopten, omdat voor mijn feature ik dat heb uitgevoerd niet wij! Dat heb ik dus ook aangepast. En me onderzoek misten nog bronnen, die heb ik dus ook toegevoegd!

**Wat goed ging:**

* Ideeën uit ontwerpen omzetten naar werkende functionaliteiten
* Zelfstandig testen en debuggen
* Nieuwe backendtechnieken leren en toepassen
* Samenwerken en communiceren binnen het team

**Wat beter kan:**

* Eerder starten met documentatie
* Regelmatiger feedback ophalen tijdens het project
* Onderzoek en ontwerpkeuzes direct vastleggen tijdens het ontwikkelproces

Terugkijkend ben ik tevreden met het eindresultaat dat ik heb neergezet. Niet alleen omdat de website en mijn feature werken, maar vooral omdat ik de feedback heb gebruikt om mijn werk verder te verbeteren. Hierdoor laat deze wiki beter zien wat ik heb onderzocht, waarom ik bepaalde keuzes heb gemaakt en wat ik tijdens het project heb geleerd.

Al met al heeft dit project mij niet alleen nieuwe technische vaardigheden bijgebracht, maar ook inzicht gegeven in hoe je onderzoek doet, ontwerpkeuzes onderbouwt, feedback verwerkt en een project van begin tot eind documenteert. Deze ervaringen neem ik mee naar toekomstige projecten, zodat ik nog gestructureerder en professioneler kan werken.

## Bronnenlijst
* Cloudinary. (z.d.). Cloudinary documentation. https://cloudinary.com/documentation

* express-fileupload. (z.d.). express-fileupload. npm. https://www.npmjs.com/package/express-fileupload

* Meteostat. (z.d.). Meteostat Python documentation. https://dev.meteostat.net/

* Multer. (z.d.). multer. npm. https://www.npmjs.com/package/multer

* OpenWeatherMap. (z.d.). API documentation. https://openweathermap.org/api

* WeatherAPI. (z.d.). API documentation. https://www.weatherapi.com/docs/