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

We zijn samen gaan nadenken over vragen zoals:
* Wat moet een bezoeker kunnen doen op de website?
* Welke dingen moeten wij zelf kunnen aanpassen via een CMS?
Door hierover te praten kregen we een duidelijk beeld van wat we wilden bouwen.

### Eerste technische idee
Mijn eerste idee voor de backend was om een weer-API toe te voegen. Bij dit idee had Ivo geholpen. Dat leek mij leuk, omdat het weer natuurlijk invloed heeft op evenementen. Bezoekers kunnen bijvoorbeeld vooraf zien wat voor weer het wordt op de dag van het evenement.
Voordat ik dit idee verder uitwerkte, heb ik onderzocht hoe weer-API's werken. Ik heb gekeken naar diensten zoals OpenWeatherMap en WeatherAPI. Deze API's maken het mogelijk om via een request actuele weersinformatie op te halen, zoals temperatuur, neerslag en windkracht.

Voordelen van een weer-API:
* actuele informatie voor bezoekers
* relatief eenvoudig te implementeren
* koppeling met externe data

Nadelen van een weer-API:
* beperkt onderdeel van de website
* afhankelijk van een externe dienst
* als het weer slecht is, is dat geen goeie marketing voor de kaartverkoop van het event.

Na dit onderzoek kwamen we tot de conclusie dat dit te klein was als backendopdracht. Daarom ben ik opnieuw gaan nadenken over een functionaliteit die meer onderdeel zou worden van de website zelf.

### Denken vanuit de gebruiker
We dachten ook na over de bezoekers van de website. Bezoekers willen snel zien welke artiesten optreden en meteen een gevoel krijgen bij het evenement.
Daarom wilde ik dat artiesten niet alleen als tekst zichtbaar waren, maar dat er ook iets interactiefs gebeurde wanneer je eroverheen hovert. Op die manier wordt de artiestenpagina niet alleen informatief, maar ook aantrekkelijker om te gebruiken.
<img width="864" height="619" alt="Scherm­afbeelding 2026-03-31 om 15 01 40" src="https://github.com/user-attachments/assets/62f2f004-052e-4902-98e1-467937bdbe5a" />

Zo ontstond het idee voor een Artists CMS. Hiermee kunnen beheerders zelf artiesten toevoegen, aanpassen en verwijderen. Dit sloot beter aan bij de wensen van de opdrachtgever en bood meer uitdaging op het gebied van backend development. Hier leerde ik dat je soms je eerste idee moet loslaten om uiteindelijk tot een betere oplossing te komen.

### Onderzoek naar uploaden van artiestenfoto's
Toen ik besloot een Artists CMS te bouwen, moest ik onderzoeken hoe gebruikers foto's konden uploaden. Hiervoor heb ik gekeken naar verschillende mogelijkheden binnen Node.js.

**Multer**
Multer is een veelgebruikte package voor Express waarmee bestanden via formulieren geüpload kunnen worden.

Voordelen:
* werkt goed samen met Express
* veel documentatie beschikbaar
* eenvoudig op te zetten

Nadelen:
* bestanden worden lokaal opgeslagen
* minder geschikt voor grote projecten met veel uploads

**Express-fileupload**
Een alternatief dat ik heb onderzocht is Express-fileupload.

Voordelen:
* eenvoudig te installeren
* weinig configuratie nodig

Nadelen:
* minder uitgebreide mogelijkheden
* minder controle over bestanden

**Cloudinary**
Cloudinary is een oplossing waarbij afbeeldingen niet op de eigen server worden opgeslagen, maar in de cloud.

Voordelen:
* geen opslagruimte nodig op de server
* automatische optimalisatie van afbeeldingen
* beter schaalbaar voor grotere projecten

Nadelen:
* afhankelijk van een externe dienst
* ingewikkelder om op te zetten

### Mijn keuze
Voor dit project heb ik gekozen voor Multer. Het was eenvoudig te implementeren en bood alles wat nodig was voor het uploaden van artiestenfoto's binnen ons CMS.
Als deze website in de toekomst verder ontwikkeld zou worden en veel meer bezoekers en uploads zou krijgen, zou ik waarschijnlijk kiezen voor een oplossing zoals Cloudinary. Daarmee worden afbeeldingen automatisch geoptimaliseerd en blijft de server minder belast.
(Screenshot van Multer-configuratie toevoegen)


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
Tijdens het ontwikkelen van mijn onderdelen heb ik regelmatig getest of alles goed bleef werken. Vooral bij het bouwen van het Artists CMS was dit belangrijk, omdat frontend, backend en database allemaal met elkaar verbonden zijn.

### Testen tijdens ontwikkeling
**Ik testte onder andere:**
* een artiest toevoegen met en zonder foto
* een artiest aanpassen zonder nieuwe afbeelding
* controleren of artiesten correct uit de database werden opgehaald
* kijken of de artiestenpagina automatisch werd bijgewerkt

Hierdoor ontdekte ik fouten snel.

### Feedback verwerken
Tijdens feedbackmomenten kreeg ik te horen dat documentatie en de wiki belangrijker waren dan ik eerst dacht. Ik was vooral bezig met coderen en begon daardoor te laat aan mijn wiki.
Na deze feedback ben ik mijn werk beter gaan documenteren en ben ik mijn proces gaan beschrijven.

### Reflectie
**Wat ging goed:**
* zelfstandig testen tijdens het bouwen
* fouten opsporen via inspect tools
* een complete feature werkend krijgen
* Wat kan beter:
* eerder starten met documentatie
* vaker tussentijdse feedback vragen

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
Backend development was voor mij nieuw tijdens dit project. Ik moest daarom veel zelf uitzoeken. Als ik ergens niet uitkwam, keek ik eerst in de lesstof, probeerde ik verschillende oplossingen en overlegde daarna met teamgenoten.
We maakten met het team afspraken over de kwaliteit van de code en gebruikten ESLint om fouten sneller te zien en de code netjes te houden 

<img width="711" height="806" alt="Scherm­afbeelding 2026-04-06 om 22 22 05" src="https://github.com/user-attachments/assets/263557bf-3c0f-4cdd-9d24-dcd14a6f53e9" />

Ook dacht ik na over gebruiksvriendelijkheid: duidelijke structuur in HTML, overzichtelijke pagina’s en genoeg witruimte.
Door dit project heb ik geleerd om niet zomaar iets te bouwen, maar eerst te bedenken hoe en waarom iets werkt. Vooral omdat dit mijn eerste keer backend was, heb ik veel nieuwe dingen geleerd en uitgeprobeerd.

## Feedback teamgenoten

<img width="875" height="167" alt="Scherm­afbeelding 2026-04-06 om 20 11 34" src="https://github.com/user-attachments/assets/72f5bd0d-904c-4915-b36e-90f2346d793f" />

<img width="906" height="300" alt="Scherm­afbeelding 2026-04-06 om 20 11 26" src="https://github.com/user-attachments/assets/7e334403-4f07-4aa0-87ff-3188ef446c02" />

<img width="906" height="269" alt="Scherm­afbeelding 2026-04-06 om 20 19 55" src="https://github.com/user-attachments/assets/6868a8f2-75cc-405c-9f3d-2cdf6dc9062b" />


## Eindreflectie
Het project TECH was voor mij een waardevolle ervaring waarin ik veel heb geleerd over zowel frontend als backend development, samenwerken in een team, en het ontwerpen van een gebruiksvriendelijke website.

Tijdens dit project heb ik ontdekt hoe belangrijk het is om een duidelijk ontwerp en plan te hebben voordat je begint met coderen. Door eerst wireframes en een Hi-Fi prototype te maken, konden we structuur aanbrengen en voorkwamen we dat we dubbel werk deden of verkeerde aannames maakten. Het koppelen van ontwerp aan techniek, bijvoorbeeld bij het Artists CMS, was een belangrijke stap waarbij ik leerde hoe een idee uit Figma kan uitgroeien tot een werkende functionaliteit op de website.

Technisch gezien heb ik veel geleerd over backend development, zoals het werken met MongoDB, Multer, en het maken van dynamische routes. Het hover-effect voor artiesten was een uitdaging waarin ik ervaring heb opgedaan met animaties en interactieve functionaliteit. Daarnaast heb ik veel geleerd over gestructureerd debuggen en het oplossen van problemen door gebruik te maken van developer tools.

Wat samenwerking betreft, heb ik ervaren hoe belangrijk communicatie is binnen een team. Door regelmatig contact via WhatsApp en het bespreken van voortgang, problemen en oplossingen, konden we efficiënt samenwerken en van elkaar leren. Het werken met GitHub leerde me hoe belangrijk het is om overzicht te houden over branches, pull requests en merge conflicts, ook als je niet de leiding hebt.

**Wat goed ging:**
* Zelfstandig testen en debuggen van code
* Ideeën uit ontwerp omzetten naar werkende functionaliteit
* Samenwerken en elkaar helpen bij technische problemen

**Wat beter kan:**
* Vroeger starten met documentatie en wiki
* Duidelijkere taakverdeling en planning vooraf
* Regelmatig tussentijdse feedbackmomenten inplannen

Al met al heeft dit project mij niet alleen nieuwe technische vaardigheden bijgebracht, maar ook inzicht gegeven in hoe je effectief samenwerkt, problemen oplost en een project van begin tot eind organiseert. Voor toekomstige projecten neem ik deze ervaringen mee om nog gestructureerder te werken, feedback sneller te verwerken, en mijn werk beter te documenteren.