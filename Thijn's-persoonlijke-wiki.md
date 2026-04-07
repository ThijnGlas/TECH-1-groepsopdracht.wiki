## Intro
In deze wiki beschrijf ik mijn ontwikkeling tijdens het project Tech. Tijdens dit project heb ik samen met mijn team gewerkt aan een website voor CENDO, een house-evenementenorganisatie in Noord-Holland.

In deze wiki laat ik zien hoe ik de verschillende competenties heb toegepast binnen mijn proces, van onderzoek en conceptontwikkeling tot realisatie en evaluatie.

Binnen het team nam ik een leidende rol aan. Ik was verantwoordelijk voor het beheren van de GitHub-repository, waaronder het mergen van pull requests en het oplossen van mergeconflicten. Daarnaast heb ik meerdere pagina’s ontwikkeld en gewerkt aan de backend.

## Oriënteren en begrijpen
Tijdens de eerste paar weken zijn wij begonnen met bepalen wat voor website wij gingen maken. Wij hebben toen de volgende 3 ideeën bedacht:
1. Website voor een house feest waar je verschillende feesten op hebt waar je uit kan kiezen.
2. Een promoter website waar je kan inloggen en door middel van reposten kan je dan kortingen / gastenlijsten krijgen.
3. Website waardoor je kan zien waar mensen zitten te pilsen.

Uiteindelijk hebben wij gekozen voor de eerste website, omdat deze het beste aansloot bij de behoeften van de gebruiker en technisch haalbaar was binnen de beschikbare tijd. Wij hebben toen onderzoek gedaan naar verschillende concurrenten en de functies die wij dachten nodig te hebben. Hierbij viel op dat veel websites gebruik maken van filters, overzichtelijke eventpagina’s en duidelijke call-to-actions zoals tickets kopen.

We hebben daarna onderzoek gedaan naar de gebruikersbelangen, we hebben onderzocht naar wat 2 verschillende gebruikers nodig zouden hebben van ons product. De feestganger heeft behoefte aan snel overzicht, filters en duidelijke informatie over evenementen.
De eigenaar wil juist eenvoudig evenementen kunnen toevoegen en beheren. De gebruikers die we hebben onderzocht zijn "de feestganger" en "eigenaar". Verder hebben we nog Job stories gemaakt van de verdere eisen, deze staan in de team wiki.

### Technisch onderzoek tussen PHP en JavaScript voor backend development
Voor backend development heb ik gekeken naar de verschillen tussen PHP en JavaScript (via Node.js). Ik heb zelf vroeger met PHP gewerkt, maar werk nu met JavaScript voor dit project. Tijdens dit project hebben we gebruik gemaakt van verschillende packages. In de loop van dit project merkte ik dat er wel degelijk een verschil zit tussen deze talen, ookal gebruik je ze voor hetzelfde, backend development.

**Algemene aanpak**<br>
PHP werkt eigenlijk vrij simpel. Elke keer als iemand een pagina opent, wordt de code uitgevoerd en daarna stopt het weer. Bij een volgende bezoek begint het opnieuw. Dat maakt het overzichtelijk en makkelijk te begrijpen, zeker als je net begint of kleinere projecten maakt.

Bij JavaScript met Node.js werkt dat anders. Daar blijft de server eigenlijk constant draaien en kan hij meerdere dingen tegelijk afhandelen. Met frameworks zoals Express kun je routes en logica opbouwen. Het is flexibeler, maar je moet wel anders nadenken, vooral omdat veel dingen asynchroon gebeuren (dus niet stap voor stap zoals bij PHP).

**Performance en schaalbaarheid**<br>
PHP is prima voor gewone websites. Het werkt snel per aanvraag en is stabiel. Voor simpele projecten merk je eigenlijk geen problemen.

Node.js is sterker als er veel gebruikers tegelijk zijn. Omdat het meerdere requests tegelijk kan verwerken zonder steeds opnieuw te starten, is het beter schaalbaar. Daarom wordt het vaak gebruikt voor API’s of apps met veel interactie. Een nadeel is dat zware berekeningen de boel kunnen vertragen, omdat alles op één hoofdproces draait.

**Security**<br>
Bij beide talen hangt security vooral af van hoe je code schrijft. PHP heeft veel ingebouwde functies en bestaat al lang, dus er zijn veel oplossingen en voorbeelden.

Bij Node.js gebruik je vaak packages om dingen veilig te maken. Bijvoorbeeld bcrypt voor wachtwoorden en xss om invoer schoon te maken. Dat werkt goed, maar je moet zelf wel weten wat je doet en alles goed instellen.

**Learning curve**<br>
PHP vond ik zelf makkelijker om te leren. Je kunt snel iets werkend krijgen zonder al te veel ingewikkelde concepten.

JavaScript met Node.js is lastiger in het begin. Vooral het werken met async code kan verwarrend zijn. Maar als je het eenmaal snapt, werkt het wel fijn. 


**Conclusie**<br>
Als ik alles vergelijk, zie ik dat PHP vooral handig is voor simpele of traditionele websites. Het is duidelijk en makkelijk in gebruik.

JavaScript met Node.js is moderner en flexibeler. Het werkt beter voor grotere projecten, API’s en apps waar veel tegelijk gebeurt. Daarom wordt het tegenwoordig ook vaker gebruikt.

Voor mij persoonlijk denk ik dat ik node vanaf nu wel vaker ga gebruiken. Dit aangezien ik het wel fijn vond om mee te werken. Ik denk wel dat ik PHP nog ga gebruiken voor simpele sites.

### Onderzoek naar juiste license voor ons project
Voor dit project heb ik onderzoek gedaan naar verschillende bestaande open-source licenties. Het doel was om een licentie te kiezen die past bij zowel het schoolproject als het feit dat de website daadwerkelijk gebruikt gaat worden voor echte evenementen.

**MIT License**

De MIT License is een veelgebruikte open-source licentie die het toestaat om code vrij te gebruiken, aan te passen en te verspreiden, zelfs voor commerciële doeleinden.

Hoewel deze licentie eenvoudig en flexibel is, bleek deze niet geschikt voor dit project. De reden hiervoor is dat de MIT License anderen toestaat om de code zonder beperkingen te hergebruiken. Dit betekent dat andere de website zouden kunnen kopiëren en gebruiken voor eigen doeleinden, wat niet fijn zou zijn omdat het project ook echt ingezet wordt.

**GNU General Public License (GPL)**

De GPL-licentie is een strengere open-source licentie die vereist dat afgeleide projecten ook open-source moeten blijven.

Hoewel dit enige bescherming zou betekenen, staat het nog steeds toe dat anderen de code gebruiken en aanpassen. Voor dit project is dit niet wat we zoeken, omdat we volledige controle willen behouden over hoe de code wordt gebruikt.

**Apache License 2.0**

De Apache License biedt extra bescherming, zoals patentrechten, en is uitgebreider dan de MIT License.

Toch blijft dit een open-source licentie die het gebruik en aanpassen van de code door anderen toestaat. Hierdoor biedt deze licentie niet de beperking die nodig is voor dit project.

Daarom is gezocht naar een duidelijkere manier om duidelijk aan te geven dat de code niet gebruikt mag worden.

**Gekozen oplossing: Proprietary / UNLICENSED**

Uiteindelijk is gekozen voor een proprietary licentie, oftewel “UNLICENSED”. Dit betekent dat alle rechten bij de makers liggen en dat het gebruik van de code zonder toestemming niet is toegestaan.

Deze keuze is gemaakt omdat het project niet alleen een schoolopdracht is, maar ook daadwerkelijk gebruikt wordt voor echte evenementen. Hierdoor heeft het project een commercieel doel en is het belangrijk om te voorkomen dat anderen de code kunnen kopiëren of hergebruiken.

Daarnaast wordt de code wel gedeeld met docenten voor beoordeling, maar dit valt onder educatief gebruik en niet onder vrije distributie.

**Conclusie**

Op basis van het onderzoek naar verschillende licenties is besloten om geen open-source licentie te gebruiken, maar te kiezen voor een proprietary oplossing.

Deze keuze sluit het beste aan bij het project omdat:

* het project commercieel gebruikt wordt
* we controle willen houden over de code
* we willen voorkomen dat anderen het project kopiëren
* de code alleen bedoeld is voor beoordeling en eigen gebruik


## Conceptualiseren & verbeelden
Op basis van deze job stories ben ik ideeën gaan ontwikkelen voor het concept. Hierbij heb ik nagedacht over hoe zowel de gebruiker als de beheerder (CMS) het systeem zouden gebruiken. 

Voor het CMS heb ik verschillende ideeën bedacht voor hoe we evenementen en gebruikers konden weergeven. Uiteindelijk heb ik gekozen voor een simpele maar duidelijke tabelweergave. Deze keuze heb ik gemaakt omdat een tabel overzichtelijk is, makkelijk schaalbaar en goed aansluit bij de behoeften van de beheerder om snel informatie te kunnen bekijken en beheren, we wilden ook dat de cms dezelfde stijl heeft, door het uiteindelijk zo te doen hoefen we niet 2 verwschillende data weergaves te maken. De andere optie was om de evenementen hetzelfde te laten zien als de events public pagina (Zie hieronder de twee opties). 

optie 1:<br>
<img width="575" height="397" alt="image" src="https://github.com/user-attachments/assets/f6e2474b-b707-408e-9a87-0f96394071b1" />

optie 2 (de uiteindelijke versie):
<img width="1000" height="auto" alt="Screenshot 2026-03-19 at 14 19 26" src="https://github.com/user-attachments/assets/d1d0a592-307f-4d0c-bfb8-d3d9cbac774d" />


Verder heb ik rekening gehouden met de gebruikersbelangen als het gaat om de huisstijl. Deze huisstijl heb ik zo ontworpen dat de belangrijkste informatie direct zichtbaar is. Hierbij heb ik gebruik gemaakt van visuele hiërarchie, zodat belangrijke elementen zoals titels en knoppen meer opvallen.
 
<img width="1000" height="auto" alt="Screenshot 2026-03-19 at 14 19 45" src="https://github.com/user-attachments/assets/542b542b-e961-4fbd-a063-03427ecb5fe9" />


Ook heb ik nog nagedacht over de volledige CMS-structuur en welke data we moesten opslaan. Zo heb ik overwogen of we een aparte locatietabel nodig hadden. Uiteindelijk heb ik hiervoor gekozen, zodat locaties herbruikbaar zijn en we hier later eenvoudig op kunnen filteren binnen evenementen. 

Er moest ook iets bedacht worden voor hoe we de lineup gingen toevoegen. Hiervoor heb ik gekozen om een simpele JavaScript-functie te maken waarmee we gemakkelijk namen kunnen toevoegen aan een array en deze vervolgens kunnen opslaan. Hierdoor werd het mogelijk om flexibel meerdere artiesten toe te voegen zonder dat de structuur van de database aangepast hoefde te worden.

<img width="284" height="145" alt="Screenshot 2026-03-19 at 14 20 16" src="https://github.com/user-attachments/assets/eb69ffb6-098f-4271-a3eb-3330bbd3a257" />


## Prototypen & uitwerken
Nadat het concept was bepaald, ben ik dit gaan uitwerken tot een werkend prototype. In eerste instantie werkten we met HTML in plaats van EJS, omdat we nog niet bekend waren met partials. Uiteindelijk heb ik hier verder onderzoek naar gedaan door vragen te stellen aan de docent en zelf online research te doen. 

Hieruit bleek dat het gebruik van EJS-partials efficiënter is, omdat herbruikbare onderdelen zoals headers en footers gemakkelijker beheerd kunnen worden. Daarom heb ik alle bestaande pagina’s omgezet naar EJS en geïmplementeerd met partials.

header index pagina, met hamburger menu:

<img width="533" height="657" alt="Screenshot 2026-03-19 at 14 21 10" src="https://github.com/user-attachments/assets/d3ca277b-3f34-4de9-b218-7021ce1ad26b" />

<img width="1000" height="auto" alt="Screenshot 2026-03-19 at 14 22 04" src="https://github.com/user-attachments/assets/e3ea7484-789d-4b52-9710-3a3d4402582c" />


Binnen ons team hebben we een werkwijze afgesproken waarbij we eerst de frontend per pagina ontwikkelden en daarna pas de backend toevoegden, indien nodig. Deze aanpak zorgde ervoor dat we eerst een duidelijk visueel overzicht hadden voordat we de lastige functionaliteit toevoegden.

Eerst heb ik dus de frontend van de evenementenpagina gemaakt. Hierbij heb ik de focus gelegd op een overzichtelijke weergave van evenementen en een duidelijke structuur voor de gebruiker.

<img width="1000" height="auto" alt="Screenshot 2026-03-19 at 14 23 30" src="https://github.com/user-attachments/assets/d2e40c73-0201-4979-89c1-f0cdfbb4afdb" />


Daarna ben ik begonnen met het CMS. Ik heb eerst de CMS-partials gemaakt, zodat herbruikbare onderdelen centraal aangepast konden worden. 

<img width="432" height="199" alt="Screenshot 2026-03-19 at 14 22 43" src="https://github.com/user-attachments/assets/e2da507b-b051-4eac-b40e-f4523e9c04f1" />

<img width="678" height="743" alt="Screenshot 2026-03-19 at 14 21 35" src="https://github.com/user-attachments/assets/013cd2ac-a02a-4c0f-a2f8-fc03473c198d" />


Vervolgens ben ik begonnen met het ontwikkelen van de users-functionaliteit, waarbij ik eerst de frontend heb gemaakt en daarna de backend heb gekoppeld.

Voor de backend moest ik een nieuwe database aanmaken, omdat er problemen waren met mijn MongoDB-verbinding waardoor ik mijn tabellen niet kon zien. Dit heb ik opgelost door de database opnieuw te configureren en correct te verbinden met het project.

### Users
Bij het aanmaken van een user sla ik de volgende gegevens op:
•	Username
•	Password
•	Email
•	Created at
•	Role

Het wachtwoord wordt gehasht door bcrypt, waardoor het niet leesbaar is in de database en de veiligheid van gebruikers wordt verhoogd. Daarnaast heb ik een role-attribuut toegevoegd. Hoewel dit nu nog niet actief wordt gebruikt, maakt dit het mogelijk om in de toekomst verschillende rechten te geven aan gebruikers.
	
<img width="504" height="533" alt="Screenshot 2026-03-19 at 14 24 27" src="https://github.com/user-attachments/assets/1c2c3d65-6ce8-47ea-ab7f-a3603248528a" />



Ook heb ik het mogelijk gemaakt om alle users op te halen en weer te geven in een tabel. In deze tabel wordt de belangrijkste informatie overzichtelijk weergegeven en kunnen gebruikers eenvoudig worden aangepast of verwijderd.

<img width="485" height="215" alt="Screenshot 2026-03-19 at 14 25 00" src="https://github.com/user-attachments/assets/764b7bfb-82c3-4e11-ad8c-87f63873c93d" />


Vervolgens heb ik door middel van een edit mode functionaliteit toegevoegd waarmee gebruikers aangepast kunnen worden. Door een edit mode mee te geven, kon ik dezelfde template hergebruiken als bij het aanmaken van een gebruiker, maar dan vooraf ingevuld met bestaande data.

<img width="639" height="347" alt="Screenshot 2026-03-19 at 14 25 14" src="https://github.com/user-attachments/assets/1aec7a22-0d1c-426b-a4a8-8ecd3a412c79" />

<img width="545" height="528" alt="Screenshot 2026-03-19 at 14 25 34" src="https://github.com/user-attachments/assets/3b732c94-5986-4c4b-8ccb-0b7c7336ae9e" />



De laatste functie die ik heb toegevoegd was het verwijderen van gebruikers. Wanneer op de verwijderknop wordt geklikt, wordt een request gestuurd naar /delete/:id, waarbij de id van de geselecteerde gebruiker wordt meegegeven.

<img width="562" height="259" alt="Screenshot 2026-03-19 at 14 25 48" src="https://github.com/user-attachments/assets/dcfd3f60-8b43-46b6-aed6-1be7c6082f27" />


### Events
Voor events heb ik eigenlijk dezelfde werkwijze aangehouden alleen is het enige wat anders is de create events. Hier heb ik namelijk met frontend js de lineup toevoeg mogelijkheid gemaakt. Hier mee kan je verschillende namen toevoegen en in een array zetten. 

Zie hier de frontend:<br>
<img width="503" height="156" alt="Screenshot 2026-03-31 at 16 23 29" src="https://github.com/user-attachments/assets/c5b2d244-afb1-4c71-a0c9-2869ae6a08a0" />

En hier de code: <br>
<img width="554" height="214" alt="Screenshot 2026-03-31 at 16 24 39" src="https://github.com/user-attachments/assets/82d66555-e404-49ab-a00c-6836d58f0839" />

<img width="806" height="603" alt="Screenshot 2026-03-31 at 16 26 49" src="https://github.com/user-attachments/assets/5ccc07ea-f3a9-4716-a56c-e191c2723862" />

We hebben ook een locaties collectie dit heb ik bewust zo bedacht aangezien we hierdoor kunnen filteren op locatie en gemakkelijk locaties kunnen herbruiken. Hiervoor heb ik de code geschreven bij events aanmaken om een select input te gebruiken.

Zie hieronder de code:<br>
<img width="601" height="296" alt="image" src="https://github.com/user-attachments/assets/b9a6d67e-b56d-4af6-b323-b129c42303bf" />


Tijdens het ontwikkelen heb ik naast deze dingen ook veel aan de andere pagina’s gewerkt aangezien er op sommige pagina’s problemen waren die lastig op te lossen waren.


## Evalueren

Tijdens het ontwikkelen van mijn functionaliteiten heb ik continu getest of alles correct werkte. Dit deed ik door verschillende scenario’s uit te proberen, zoals het invullen van formulieren met ontbrekende of foute data. Hierdoor kon ik controleren of de functionaliteiten goed omgingen met deze problemen.

Daarnaast heb ik feedback ontvangen van de docent over de package.json. Deze moest professioneler worden ingericht door een juiste licentie te kiezen en de metadata correct in te vullen. Op basis van deze feedback heb ik de package.json aangepast, waardoor het project beter voldoet aan de professionele standaarden.

Dit was eerst de package.json:<br>
<img width="642" height="738" alt="Screenshot 2026-03-24 at 12 29 45" src="https://github.com/user-attachments/assets/4b13632a-1adc-4a4f-93ee-bcdfac040691" />

En dit is de verbeterde versie:
<img width="1000" height="auto" alt="Screenshot 2026-03-24 at 12 43 37" src="https://github.com/user-attachments/assets/3979fef4-bbc4-42b1-82d4-4d4a721bc1b6" />

Tijdens het ontwikkelen liepen we tegen een probleem aan waarbij slechts één gebruiker kon inloggen en gebruikers niet correct uit de database werden opgehaald. 

Samen met Finn en Sonja heb ik dit onderzocht. In eerste instantie dachten zij dat het probleem lag bij de verwerking van e-mailadressen (email.trim().toLowerCase()), omdat het uitschakelen hiervan tijdelijk leek te werken.

Na verder onderzoek bleek het probleem te liggen in de configuratie van het .env bestand, waarschijnlijk veroorzaakt tijdens het toevoegen van de secret key voor sessies. Nadat dit was opgelost, werkte de authenticatie correct en werden gebruikers weer goed opgehaald en weergegeven.

Daarnaast heb ik gedurende het project meerdere technische problemen opgelost, zoals fouten die ontstonden door mergeconflicten of onvolledig werkende pagina’s. Door deze problemen systematisch te analyseren en op te lossen, heb ik de stabiliteit van de applicatie verbeterd.

https://github.com/ThijnGlas/TECH-1-groepsopdracht/pulls?q=is%3Apr+is%3Aclosed

### Gebruikerstesten van de website

**Intro**
Hallo, voor een project hebben wij een website ontwikkeld voor house evenementen. Op deze website kun je verschillende feesten bekijken en tickets vinden.

We willen graag jouw hulp om te testen hoe gebruiksvriendelijk deze website is.
Tijdens de test vragen we je om hardop te denken, zodat we begrijpen wat je doet en waarom.

---

### Test 1
**Naam:** Sarah de Boer
**Leeftijd:** 20

**Algemene vragen:**

Ga jij vaak naar feesten?

_Ja zeker 2 keer per maand_

Haal jij soms tickets voor feesten?

_Ja voor sommige feesten, niet altijd want andere mensen halen ze ook soms._

Via waar haal je meestal je tickets?

_Als er goedkope tickets zijn op ticketswap daar maar anders via de website of in reseller groepen._

**Scenario**

Je hebt op social media een nieuw house evenement gevonden, je vrienden zijn hier ook in geïnteresseerd. Je gaat dus onderzoek doen naar het feest om te kijken wanneer het is en kaartjes te kopen.

**Opdrachten:**

Je komt aan op de website en ben benieuwd naar de verschillende evenementen die ze aan te bieden hebben. Wat is je volgende stap?

_Ik ga naar "view our events"_

Je bent aan het kijken naar het evenementen scherm. Je kan alleen in april naar een feest, wat is jouw volgende stap?

_Ik gebruik de filter om te filteren op maanden._

Je hebt besloten welk feest je heen wilt. Je bent erg benieuwd naar het adres zodat je weet waar je heen moet. Waar kan je dit vinden?

_Ik klik op het feest voor meer informatie, daar zie ik het adres staan. (ze klikt er niet op aangezien ze niet door had dat je er op kon klikken.)_

Je wilt nu een kaartje kopen, wat is je volgende stap?

_Ik klik op get tickets, er gebeurt niks. (dit klopt want die moet nog naar de externe eventix site gelinkt worden)_

Je bent benieuwd naar de minimum leeftijd en regels. Waar kan je deze vinden?

_Ik ga naar de FAQ en klik op de minimum age balk._

**Evaluatie**

Wat vond je van de website?

_De website was erg duidelijk en overzichtelijk._

Was het makkelijk om een feest te vinden?

_Ja heel erg._

Past de website bij een house feest?

_De video op de homepage maakt het wel duidelijk maar misschien kunnen jullie nog wat meer video's toevoegen._

Wat zou je veranderen?

_Niks denk ik, het is een duidelijke site alles was makkelijk te vinden._

---

### Test 2
**Naam:** Sylvester Glas
**Leeftijd:** 20

**Algemene vragen:**

Ga jij vaak naar feesten?

_Ja elk weekend_

Haal jij soms tickets voor feesten?

_Ja_

Via waar haal je meestal je tickets?

_Ligt aan of het uitverkocht is, maar meestal op de website van de organisatie._

**Scenario**

Je hebt op social media een nieuw house evenement gevonden, je vrienden zijn hier ook in geïnteresseerd. Je gaat dus onderzoek doen naar het feest om te kijken wanneer het is en kaartjes te kopen.

**Opdrachten:**

Je komt aan op de website en ben benieuwd naar de verschillende evenementen die ze aan te bieden hebben. Wat is je volgende stap?

_Ik klik op de knop._

Je bent aan het kijken naar het evenementen scherm. Je kan alleen in april naar een feest, wat is jouw volgende stap?

_Ik scroll naar de maand april._

Je hebt besloten welk feest je heen wilt. Je bent erg benieuwd naar het adres zodat je weet waar je heen moet. Waar kan je dit vinden?

_Ik klik op het feest en druk op het adres, deze brengt me naar google maps._

Je wilt nu een kaartje kopen, wat is je volgende stap?

_Ik klik op tickets._

Je bent benieuwd naar de minimum leeftijd en regels. Waar kan je deze vinden?

_Ik ga naar FAQ in de navigatie en zoek daar regels of zoiets. Daarna klik ik op FAQ daar zie ik de minimum age._

**Evaluatie**

Wat vond je van de website?

_Heel clean en duidelijk._

Was het makkelijk om een feest te vinden?

_Ja ik kon meteen wat vinden wat bij mij paste._

Past de website bij een house feest?

_Het is wel erg wit dus misschien kan je kijken naar meer kleur._

Wat zou je veranderen?

_Misschien meer kleur en foto's erin verwerken._

---

### Test 3
**Naam:** Luc Nijkamp
**Leeftijd:** 21

**Algemene vragen:**

Ga jij vaak naar feesten?

_Ja elke maand 1 x_

Haal jij soms tickets voor feesten?

_Ja, meestal zelf maar soms ook via vrienden._

Via waar haal je meestal je tickets?

_Meestal via de officiële website van het evenement of via TicketSwap als het uitverkocht is._

**Scenario**

Je hebt op social media een nieuw house evenement gevonden, je vrienden zijn hier ook in geïnteresseerd. Je gaat dus onderzoek doen naar het feest om te kijken wanneer het is en kaartjes te kopen.

**Opdrachten:**

Je komt aan op de website en ben benieuwd naar de verschillende evenementen die ze aan te bieden hebben. Wat is je volgende stap?

_Ik kijk eerst even rond op de homepage en klik daarna op "view our events"._

Je bent aan het kijken naar het evenementen scherm. Je kan alleen in april naar een feest, wat is jouw volgende stap?

_Ik zoek of er een filter is en klik op april._

Je hebt besloten welk feest je heen wilt. Je bent erg benieuwd naar het adres zodat je weet waar je heen moet. Waar kan je dit vinden?

_Ik klik op het event en kijk bij de details, daar zie ik het adres staan._

Je wilt nu een kaartje kopen, wat is je volgende stap?

_Ik klik op de ticket knop._

Je bent benieuwd naar de minimum leeftijd en regels. Waar kan je deze vinden?

_Ik kijk naar de FAQ en zie daar de minimum leeftijd._

**Evaluatie**

Wat vond je van de website?

_Overzichtelijk en makkelijk te gebruiken._

Was het makkelijk om een feest te vinden?

_Ja dat ging snel._

Past de website bij een house feest?

_Het ziet er netjes uit maar mag misschien iets meer energie uitstralen._

Wat zou je veranderen?

_Misschien meer video's en foto's._

---

### Verbeterplan na testen

Na het uitvoeren van drie gebruikerstesten heb ik een aantal verbeterpunten vastgesteld.

De website werd over het algemeen als duidelijk ervaren, maar meerdere testers gaven aan dat de stijl wat saai overkomt voor een house website. We gaan dus kijken of we dit kunnen verbeteren. Daarnaast was het niet duidelijk dat je op een adres kon klikken voor google maps, dus maken we de klikbare elementen op de eventdetailpagina duidelijker.

Verder gaan we zodra we edities hebben gehad foto's en video's hiervan toevoegen aan de website. Als laatste voegen we op de homepagina een knop toe om het geluid van de video aan te zetten.


## Samen ontwerpen
Tijdens het project speelde samenwerking een belangrijke rol. We hebben gebruikgemaakt van GitHub om gezamenlijk aan de code te werken en wijzigingen te beheren. Binnen het team nam ik een leidende rol aan, waarbij ik verantwoordelijk was voor het mergen van pull requests en het oplossen van mergeconflicten.

Pull requests werden gezamenlijk besproken, zowel tijdens contactmomenten als via WhatsApp. Hierdoor konden we keuzes onderbouwen en fouten tijdig signaleren.

Daarnaast was er binnen het team sprake van continue communicatie over ontwerp- en technische keuzes. Door regelmatig feedback aan elkaar te vragen en elkaar te helpen bij problemen, hebben we als team efficiënter kunnen werken en de kwaliteit van het product verbeterd.

We hebben ook een feedback sessie gehad waar we elkaar feedback gaven, dit is de feedback die ik heb gekregen per persoon:

**Ruben**
Top:
Je neemt de leiding goed en hebt me met jouw kennis ook zeker verder geholpen als ik ergens vast liep, of we een technisch probleem hadden als team wist jij het vaak op te lossen!

Tip:
Probeer soms je eigen ideeën iets meer los te laten en ook in teamverband ruimte te geven aan andermans ideeën  


**Finn**
Top:
Je bent goed in het uitvoeren van je taken en begrijpt duidelijk wat er van je verwacht wordt. Je houdt overzicht over deadlines en weet goed wat er moet gebeuren. Daarnaast ben je behulpzaam en sta je klaar om anderen te helpen wanneer daarom gevraagd wordt.

Tip:
Probeer een meer open houding aan te nemen wanneer anderen hun werk of ideeën delen. Het is niet altijd nodig om direct te laten zien dat jij denkt dat het beter kan; soms helpt het om eerst te luisteren en de ander de ruimte te geven.

**Tin**
Top:
Tijdens de lessen neem je een actieve rol in het plannen van het werk en het verdelen van taken. Hierdoor weet iedereen wat er gedaan moet worden en verloopt de samenwerking gestructureerd.

Tip:
Probeer naast het verdelen van taken ook regelmatig te checken of iedereen op schema ligt en of iemand hulp nodig heeft. Zo blijft het team nog beter samenwerken.

Uit deze feedback haal ik dus dat mijn sterke punten liggen in het nemen van leiding, het overzicht bewaken en het helpen van teamgenoten bij technische problemen. Een duidelijk verbeterpunt dat is genoemd is dat ik soms te snel mijn eigen ideeën doordruk en te weinig ruimte laat voor anderen. Dit is iets wat ik in een volgend project bewuster mee wil nemen.


## Professioneel & georganiseerd ontwerpen
Om het project gestructureerd te laten verlopen, hebben we gebruikgemaakt van GitHub als centrale plek voor onze code en documentatie. Hierin hielden we onze voortgang bij en werkten we samen via branches en pull requests. Ook maakte we gebruik van de projects in github, hier hebben we taken die nog gedaan moesten worden bijgehouden voor een duidelijke planning.

<img width="1000" height="auto" alt="Screenshot 2026-03-24 at 12 19 50" src="https://github.com/user-attachments/assets/11eb4844-e387-4fa6-ac39-af1b05de8974" />


We maakten gebruik van een duidelijke werkwijze waarbij taken werden verdeeld binnen het team en iedereen verantwoordelijk was voor zijn eigen onderdelen. Door deze structuur konden we overzicht houden en effectief samenwerken aan het project.


## Vakkundig en onderzoekend ontwerpen
Tijdens het hele proces heb ik rekening gehouden met professionele standaarden binnen zowel design als development. We hebben als team afspraken gemaakt over codekwaliteit, zoals het gebruik van camelCase en het consistent toepassen van puntkomma’s.

Om deze afspraken te handhaven hebben we gebruikgemaakt van ESLint. Ik heb deze geïnstalleerd en geconfigureerd binnen het project, zodat code automatisch gecontroleerd werd op fouten en consistentie.

<img width="607" height="673" alt="Screenshot 2026-03-19 at 14 49 18" src="https://github.com/user-attachments/assets/8b04fb66-9111-41a2-a1fe-8a621e8139a7" />


Daarnaast heb ik rekening gehouden met visuele hiërarchie en consistentie binnen het ontwerp, zodat belangrijke elementen duidelijk zichtbaar zijn voor de gebruiker. Ook heb ik gebruik gemaakt van witruimte om de interface overzichtelijk en gebruiksvriendelijk te houden.

Waar mogelijk heb ik ook rekening gehouden met toegankelijkheid, bijvoorbeeld door duidelijke structuur in HTML en logische opbouw van pagina’s.

## Afsluiting
Tijdens dit project heb ik mij vooral ontwikkeld op het gebied van backend development in JavaScript. Ik had al ervaring met backend development in een andere programmeertaal, namelijk PHP, maar heb tijdens dit project geleerd hoe ik dit kan toepassen binnen een JavaScript-omgeving met een database.

Daarnaast heb ik mij ontwikkeld in het werken met GitHub en samenwerken binnen een team. Op het begin liepen we hier nog mee vast en vonden we dit echt lastig maar nu hebben we uiteindelijk toch goed samen kunnen werken hierin.

