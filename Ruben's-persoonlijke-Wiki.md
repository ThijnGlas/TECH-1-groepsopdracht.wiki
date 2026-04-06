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
Begin van het project
In het begin moesten we als team bedenken wat voor website we wilden maken. We waren hier eigenlijk vrij snel uit, omdat Thijn en ik al eerder hadden gesproken over een eigen house-event. Daardoor voelde het project meteen serieus en realistisch.
We zijn samen gaan nadenken over vragen zoals:
* Wat moet een bezoeker kunnen doen op de website?
* Welke dingen moeten wij zelf kunnen aanpassen via een CMS?
* Door hierover te praten kregen we een duidelijk beeld van wat we wilden bouwen.

### Eerste technische idee
Mijn eerste idee voor de backend was om een weer-API toe te voegen. Bij dit idee had Ivo geholpen. Dat leek mij leuk, omdat het weer natuurlijk invloed heeft op evenementen. Later kwamen we erachter dat dit eigenlijk te klein was als backendopdracht.
Daarom heb ik opnieuw gekeken naar wat beter bij mijn rol zou passen. Ik wilde iets maken dat echt onderdeel werd van de website zelf. Zo ontstond het idee om een systeem te bouwen waarmee je artiesten kan toevoegen via een CMS.
Hier leerde ik dat je soms je eerste idee moet loslaten om tot een betere oplossing te komen.

### Denken vanuit de gebruiker
We dachten ook na over de bezoekers van de website. Bezoekers willen snel zien welke artiesten optreden en meteen een gevoel krijgen bij het evenement.
Daarom wilde ik dat artiesten niet alleen als tekst zichtbaar waren, maar dat er ook iets interactiefs gebeurde wanneer je eroverheen hovert.
<img width="864" height="619" alt="Scherm­afbeelding 2026-03-31 om 15 01 40" src="https://github.com/user-attachments/assets/62f2f004-052e-4902-98e1-467937bdbe5a" />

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
Tijdens dit project was samenwerken natuurlijk essentieel. We werkten in verschillende branches, maar moesten wel weten wat en waar iets gebeurde.
Voor het coderen moesten we eerst een ontwerp hebben en hebben we daar samen over nagedacht. We maakten dat ontwerp in Figma, dat is een handig systeem waar je met z’n vieren goed kan samenwerken.
We hadden het meeste contact via WhatsApp. Daarin hielden we elkaar op de hoogte en stelden we vragen als iets niet duidelijk was. We hielden elkaar ook op de hoogte van wat we deden, zodat we niet in elkaars werk gingen zitten. Soms was het even zoeken wie wat oppakte, maar uiteindelijk ging dat steeds beter. Als iemand ergens niet uitkwam, hielpen we elkaar. Daardoor konden we sneller verder en leerden we ook van elkaar.

<img width="1000" height="auto" alt="Scherm­afbeelding 2026-04-06 om 20 32 48" src="https://github.com/user-attachments/assets/1c67d046-73d2-43cf-9572-21a37121d734" />
(foto Figma bestand met meerdere teamleden actief)

### Werken met GitHub
Voor het samenwerken aan de code gebruikten we GitHub. We werkten allemaal in onze eigen branch, zodat we tegelijk konden werken zonder elkaars code te overschrijven.
Als iets af was, voegden we het samen met de main branch. Dit deden we niet zomaar, maar we keken eerst of alles goed werkte. We bespraken dingen ook samen, vaak tijdens de les of via WhatsApp. Daardoor konden we uitleggen wat we hadden gemaakt en fouten sneller vinden.
Soms ontstonden er merge conflicts, vooral als we in dezelfde bestanden werkten. Deze hebben we opgelost door goed naar de code te kijken en samen te overleggen.

**Wat ik heb geleerd****
* Hoe branches werken
* Het belang van structuur en afspraken binnen Git
* Samenwerken en elkaar helpen bij problemen
* Pull requests bespreken en fouten sneller vinden

### Reflectie op samenwerken
**Wat ging goed?**
* duidelijke communicatie
* elkaar helpen bij problemen
* pull requests bespreken
* Wat kon beter?
* duidelijke taakverdeling vooraf
* gezamenlijke meetings plannen

## 6. Professioneel & Georganiseerd Ontwerpen
Tijdens het project gebruikten we GitHub als centrale plek voor code en planning.

**We werkten met:**
* branches
* pull requests
* GitHub Projects voor taken

<img width="1000" height="auto" alt="Scherm­afbeelding 2026-04-06 om 20 27 05" src="https://github.com/user-attachments/assets/4156e735-d813-4020-b850-01e78fb8c873" />

**Het project verliep in fases:**
* Oriëntatie
* Ontwerp
* Uitwerking
* Testen & verbeteren

Belangrijke keuzes werden vastgelegd in commits, pull requests en deze wiki.

<img width="903" height="806" alt="Scherm­afbeelding 2026-04-06 om 20 48 12" src="https://github.com/user-attachments/assets/59fa009d-46d5-40df-8a7f-0c09476359bf" />
(foto commit geschiedenis GitHub)

Ik leerde dat professioneel werken niet alleen programmeren is, maar ook plannen, samenwerken en documenteren.

## 7. Onderzoekend & Vakkundig Ontwerpen
Backend development was voor mij nieuw tijdens dit project. Daardoor moest ik veel zelf uitzoeken.
Wanneer ik ergens niet uitkwam:
zocht ik documentatie op
probeerde ik verschillende oplossingen
overlegde ik daarna met teamgenoten
We maakten binnen het team afspraken over codekwaliteit en gebruikten ESLint om fouten sneller te zien en consistent te werken.
Ook dacht ik na over gebruiksvriendelijkheid:
duidelijke structuur in HTML
overzichtelijke layout
voldoende witruimte
Door dit project heb ik geleerd om niet zomaar iets te bouwen, maar eerst na te denken over hoe en waarom iets werkt. Vooral omdat dit mijn eerste keer backend was, heb ik veel nieuwe dingen ontdekt en uitgeprobeerd.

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