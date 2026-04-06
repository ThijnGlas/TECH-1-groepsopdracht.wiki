# Wiki Ruben Verhoeven

## Introductie
Tijdens het project TECH heb ik samen met mijn team gewerkt aan een website voor een house-evenement. Het idee hiervoor kwam omdat Thijn en ik al langer het plan hadden om ooit zelf een evenement te organiseren. Toen we hoorden dat we een website mochten bouwen mét backend, vonden we dit een goede kans om dat idee echt uit te werken.
In deze wiki beschrijf ik mijn ontwikkeling aan de hand van de competenties. Ik vertel wat ik heb gedaan, wat ik heb geleerd en hoe ik binnen het team heb gewerkt.
Mijn rol binnen het project was:
* meewerken aan wireframes en het prototype voordat we gingen coderen
* frontend pagina’s bouwen
* het ontwikkelen van het Artists CMS (backend gedeelte)


## Competenties;
## 1. Oriënteren & Begrijpen
Begin van het project
In het begin moesten we als team bedenken wat voor website we wilden maken. We waren hier eigenlijk vrij snel uit, omdat Thijn en ik al eerder hadden gesproken over een eigen house-event. Daardoor voelde het project meteen serieus en realistisch.
We zijn samen gaan nadenken over vragen zoals:
Wat moet een bezoeker kunnen doen op de website?
Welke dingen moeten wij zelf kunnen aanpassen via een CMS?
Door hierover te praten kregen we een duidelijk beeld van wat we wilden bouwen.

Eerste technische idee
Mijn eerste idee voor de backend was om een weer-API toe te voegen bij dit idee had Ivo geholpen. Dat leek mij leuk, omdat het weer natuurlijk invloed heeft op evenementen. Later kwamen we erachter dat dit eigenlijk te klein was als backendopdracht.
Daarom heb ik opnieuw gekeken naar wat beter bij mijn rol zou passen. Ik wilde iets maken dat echt onderdeel werd van de website zelf. Zo ontstond het idee om een systeem te bouwen waarmee je artiesten kan toevoegen via een CMS.
Hier leerde ik dat je soms je eerste idee moet loslaten om tot een betere oplossing te komen.
Denken vanuit de gebruiker
We dachten ook na over de bezoekers van de website. Bezoekers willen snel zien welke artiesten optreden en meteen een gevoel krijgen bij het evenement.
Daarom wilde ik dat artiesten niet alleen als tekst zichtbaar waren, maar dat er ook iets interactiefs gebeurde wanneer je eroverheen hovert.
<img width="864" height="619" alt="Scherm­afbeelding 2026-03-31 om 15 01 40" src="https://github.com/user-attachments/assets/62f2f004-052e-4902-98e1-467937bdbe5a" />


## 2. Conceptualiseren & Verbeelden
### Wireframes en prototype maken
Voordat we begonnen met coderen hebben we eerst een Hi-Fi prototype gemaakt in Figma. Ik heb hier actief aan meegewerkt. Dit hielp ons enorm, omdat we eerst konden zien hoe de website eruit zou gaan zien voordat we code gingen schrijven.
Ik werkte mee aan onder andere:
* FAQ pagina
* Huisregels pagina
* Artiesten pagina
* Contact pagina
* Pre-register pagina
* Event detail pagina

### Huisstijlblad
We maakten ook een huisstijlblad met kleuren, fonts en stijlafspraken. Hierdoor bleef de website overal hetzelfde aanvoelen en kreeg het project een duidelijke identiteit.
<img width="641" height="480" alt="Scherm­afbeelding 2026-03-31 om 15 03 30" src="https://github.com/user-attachments/assets/ca5f52b5-797b-4053-a9be-31e00236e65b" />

Door eerst te ontwerpen wisten we:
* hoe de navigatie werkte
* welke pagina’s iedereen ging bouwen
* hoe de website eruit moest zien

Dit maakte het coderen later veel overzichtelijker en voorkwam dat we dingen dubbel of verkeerd zouden bouwen.

### Idee voor de artiestenfeature
Tijdens het ontwerpen bedacht ik dat het vet zou zijn als:
* je artiesten in het CMS kan toevoegen
* je daar een foto bij uploadt
* die foto verschijnt wanneer je over de naam hovert

Hier ontstond voor mij voor het eerst de koppeling tussen design en backend. Het begon als een ontwerpidee in Figma, maar werd later een echte interactieve functionaliteit op de website.

## Redesigns maken
Samen met Finn heb ik later twee redesigns gemaakt om te onderzoeken of het ontwerp visueel sterker kon worden.
We vonden dat het oorspronkelijke design nog iets te rustig was en niet helemaal de energie van een house-event uitstraalde. Daarom hebben we nieuwe varianten ontworpen waarin we experimenteerden met stijl en sfeer.
Bij de redesigns heb ik gekeken naar:
### Kleuren
Eerst kozen we rood/oranje tinten om warmte en energie uit te stralen. Later voegden we meer wit- en beige tinten toe zodat het ontwerp rustiger en overzichtelijker werd.

### Lettertype
We kozen een speelser en opvallender font zodat de website minder standaard aanvoelde en beter bij het evenement paste.
Layout en indeling
Elementen werden duidelijker geplaatst zodat informatie sneller scanbaar werd voor de gebruiker.

(foto redesign 1)
(foto redesign 2)

Uiteindelijk hebben we besloten deze redesigns nog niet door te voeren, omdat dit te veel tijd zou kosten binnen de planning van het project. Wel hebben we afgesproken dat deze ideeën later nog gebruikt kunnen worden.

Door dit proces heb ik geleerd dat:
* ontwerpen niet meteen perfect hoeft te zijn
* itereren een normaal onderdeel van design is
* planning soms bepaalt welke ideeën je wel of niet uitvoert

### Backend Artists CMS
Dit was mijn grootste onderdeel binnen het project.
Ik heb een systeem gebouwd waarmee je artiesten kan beheren via het CMS.
Je kan:
* artiest toevoegen
* artiest aanpassen
* artiest verwijderen
* elke artiest heeft een naam en een foto
* foto uploaden via Multer
Voor het uploaden van foto’s gebruikte ik Multer, waardoor bestanden via een formulier naar de server gestuurd kunnen worden.
<img width="716" height="486" alt="Scherm­afbeelding 2026-03-31 om 15 16 43" src="https://github.com/user-attachments/assets/5c1e056a-3eb8-47a9-be72-98ecb93ab0dd" />

### Wat er gebeurt
de foto wordt opgeslagen in public/uploads/artists/
elke upload krijgt een unieke naam
het pad naar de foto wordt opgeslagen in MongoDB
Als je een artiest bewerkt hoef je niet verplicht een nieuwe foto te uploaden. De oude afbeelding blijft dan gewoon bestaan.
<img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 04 19" src="https://github.com/user-attachments/assets/6e678260-bfce-4507-b97e-4b0004e3467b" /> <img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 04 57" src="https://github.com/user-attachments/assets/12c09b68-23b9-4b06-a746-e44562060f7e" />

Hier merkte ik voor het eerst echt hoe een idee uit het ontwerp veranderde in een werkende backend functionaliteit.

### Routes maken
In artists.js heb ik routes gemaakt voor:
* artiesten ophalen
* nieuwe artiest aanmaken
* artiest bewerken
* artiest verwijderen

Hiervoor gebruikte ik ObjectId, zodat MongoDB wist welke artiest aangepast moest worden.
Toen dit werkte voelde het voor mij alsof ik voor het eerst een complete backend feature had gebouwd.

### Dynamische artiestenpagina
Daarna heb ik de artiestenpagina gekoppeld aan de database.
De namen stonden niet meer hardcoded in HTML maar werden automatisch opgehaald.
De layout:
* 5 artiesten per rij
* puntjes tussen namen
* afwisselende kleuren

Dit heb ik gemaakt met een forEach loop en index % 5.
<img width="685" height="490" alt="Scherm­afbeelding 2026-03-31 om 15 06 43" src="https://github.com/user-attachments/assets/331ddb6a-d19e-44ac-b0c1-3c392a76bed1" /> <img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 05 45" src="https://github.com/user-attachments/assets/a920a109-7316-46a0-a0a9-a920150fc7b6" />

### Hover effect en animatie
Het leukste gedeelte vond ik het hover effect.
Wanneer je over een artiestnaam gaat:
* verschijnt de artiestfoto bij je muis
* volgt de foto je cursor
* komt de afbeelding soepel in beeld

Ik gebruikte hiervoor requestAnimationFrame zodat de beweging vloeiend aanvoelt.

Daarnaast zorgde ik ervoor dat:
* de actieve artiest wit wordt
* andere namen achter de foto verdwijnen
* alles correct zichtbaar blijft met z-index

Dit was technisch best lastig, maar uiteindelijk werkte het precies zoals ik het voor ogen had.
<img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 07 41" src="https://github.com/user-attachments/assets/0804d115-82aa-448e-8839-8f0824317963" />


## 3. Prototypen & Uitwerken
### Wireframes en prototype maken
Voordat we begonnen met coderen hebben we als team eerst gewerkt aan het ontwerp van de website in Figma. Ik heb hier actief aan meegewerkt door mee te denken over de structuur, layout en gebruikerservaring van verschillende pagina’s.
We maakten eerst wireframes om te bepalen:
* hoe de navigatie zou werken
* welke informatie per pagina moest komen
* hoe bezoekers door de website zouden bewegen

Daarna hebben we dit uitgewerkt naar een Hi-Fi prototype waarin kleuren, typografie en stijlkeuzes werden vastgelegd.
Ik werkte mee aan onder andere:
* FAQ pagina
* Huisregels pagina
* Artiesten pagina
* Contact pagina
* Pre-register pagina
* Event detail pagina
<img width="713" height="187" alt="Scherm­afbeelding 2026-03-31 om 14 57 13" src="https://github.com/user-attachments/assets/a3b58127-1c7b-4ff6-b0c8-418c671d9377" />

Door eerst te ontwerpen voordat we gingen coderen, wist iedereen:
* hoe de website eruit moest zien
* welke pagina’s gebouwd moesten worden
* hoe frontend en backend later samen zouden werken

Dit zorgde ervoor dat het coderen veel overzichtelijker werd en we minder fouten maakten.

### Van prototype naar code
Na het afronden van het prototype zijn we begonnen met het bouwen van de website. Ik heb meerdere frontendpagina’s ontwikkeld op basis van het Figma ontwerp.
In het begin gebeurde het dat ik een pagina bouwde die Tin ook al had gemaakt. Omdat hij die les niet aanwezig was, hadden we dit niet goed afgestemd. Hierdoor deden we dubbel werk.
Daarna hebben we afgesproken dat iedereen zijn naam boven een Figma-pagina zette. Hierdoor werd meteen duidelijk wie verantwoordelijk was voor welke pagina.
Dit leerde mij hoe belangrijk duidelijke taakverdeling is binnen een developmentteam.
(foto eerste gecodeerde pagina)

### Idee naar werkende feature: Artists CMS
Tijdens het ontwerpen ontstond bij mij het idee om de artiestenpagina interactiever te maken. Ik wilde dat artiesten niet alleen zichtbaar waren als tekst, maar dat er een visuele ervaring ontstond wanneer je eroverheen hovert.
Vanuit dit ontwerpidee ben ik het Artists CMS gaan ontwikkelen.
Hiermee kon je:
* artiesten toevoegen via het CMS
* een foto uploaden
* de artiest automatisch laten verschijnen op de website

Hier merkte ik voor het eerst hoe ontwerp en techniek samenkomen: een idee uit Figma werd uiteindelijk een echte werkende functionaliteit.
(foto ontwerp artiestenpagina in Figma naast live website)

### Werken met partials en debuggen
Tijdens het bouwen werkten we met partials voor de header en footer, zodat deze onderdelen centraal beheerd konden worden.
Bij het ontwikkelen van de pre-register pagina liep ik tegen een probleem aan waarbij de hamburgerbutton niet zichtbaar was. Omdat mijn teamgenoten niet aanwezig waren, heb ik hulp gevraagd aan Ivo.
Samen onderzochten we het probleem via de browser inspector. Daar zagen we dat de button wel bestond, maar verborgen werd door CSS.
Door stap voor stap CSS uit te commenten ontdekte ik uiteindelijk dat een margin-bottom van een andere button de layout verschoof, waardoor de header buiten beeld kwam.
Ik loste dit op door een aparte class te maken zodat de styling alleen op de juiste button werd toegepast.
Hierdoor leerde ik:
* gestructureerd debuggen
* developer tools gebruiken
* layoutproblemen analyseren in plaats van direct code te herschrijven

## 4. Evalueren

Tijdens het ontwikkelen van mijn onderdelen heb ik regelmatig getest of alles goed bleef werken. Vooral bij het bouwen van het Artists CMS was dit belangrijk, omdat frontend, backend en database allemaal met elkaar verbonden zijn.

### Testen tijdens ontwikkeling

Ik heb mijn functionaliteiten vooral getest door zelf verschillende situaties uit te proberen, zoals:

* een artiest toevoegen met en zonder foto
* een artiest aanpassen zonder nieuwe afbeelding te uploaden
* controleren of artiesten correct uit de database werden opgehaald
* kijken of de artiestenpagina automatisch werd bijgewerkt na wijzigingen

Door dit steeds tussendoor te testen kon ik fouten snel ontdekken en oplossen voordat ze grotere problemen werden.


### Debuggen en verbeteren

Tijdens het project liep ik tegen meerdere problemen aan. Een voorbeeld hiervan was het probleem met de header waarbij de hamburgerbutton niet zichtbaar was.

Samen met Ivo heb ik dit onderzocht via de browser inspector. Uiteindelijk bleek dat een margin-bottom van een andere button de header omhoog duwde. Door systematisch CSS uit te commenten vond ik de oorzaak.

Hierdoor leerde ik:

* problemen stap voor stap analyseren
* niet meteen aannames doen
* gebruik maken van developer tools


### Evaluatie van backend functionaliteit

Bij het bouwen van het Artists CMS heb ik gecontroleerd of:

* uploads correct werden opgeslagen
* oude foto's behouden bleven bij edits
* routes goed werkten
* database queries geen errors gaven

Toen alles werkte heb ik getest of de artiestenpagina automatisch data uit de database haalde in plaats van hardcoded content.

Dit bevestigde dat mijn backend en frontend goed samenwerkten.


### Feedback verwerken

Tijdens feedbackmomenten kreeg ik onder andere te horen dat documentatie en de wiki belangrijker waren dan ik eerst dacht. Ik was vooral bezig met coderen en begon daardoor te laat aan mijn wiki.

Na deze feedback ben ik mijn werk beter gaan documenteren en ben ik mijn proces gaan beschrijven.


### Reflectie

Wat ging goed:

* zelfstandig testen tijdens het bouwen
* fouten opsporen via inspect tools
* een complete feature werkend krijgen van CMS tot frontend

Wat kan beter:

* eerder starten met documentatie
* vaker tussentijdse feedback vragen


### Verbeteringen voor een volgende iteratie

Als ik het project opnieuw zou doen zou ik:

* eerder gebruikerstesten uitvoeren
* testmomenten bewuster plannen
* mijn werk sneller documenteren zodat evalueren makkelijker wordt


## 5. Samen Ontwerpen
### Samenwerking binnen het team
Tijdens het project speelde samenwerking een belangrijke rol. Omdat we met meerdere mensen tegelijk aan dezelfde website werkten, was het belangrijk om goed te communiceren en duidelijke afspraken te maken.
Voordat we begonnen met coderen hebben we eerst samen gewerkt aan het ontwerp in Figma. Hierdoor had iedereen hetzelfde beeld van hoe de website eruit moest komen te zien en konden we later efficiënter bouwen. We overlegden regelmatig over ontwerpkeuzes, pagina-indelingen en functionaliteiten.
Door samen te ontwerpen voorkwamen we dat iedereen iets anders zou maken.
(foto Figma bestand met meerdere teamleden actief)

### Werken met GitHub
Voor de samenwerking aan de code maakten we gebruik van GitHub. Hiermee konden we allemaal aan onze eigen onderdelen werken zonder elkaars werk te overschrijven.
Binnen het team nam ik een meer leidende rol aan bij het beheren van de repository. Ik was onder andere verantwoordelijk voor:
het mergen van pull requests;
controleren of code goed werkte voordat deze werd samengevoegd;
het oplossen van mergeconflicten wanneer meerdere mensen aan dezelfde bestanden werkten.
Pull requests werden niet zomaar gemerged. We bespraken deze vaak samen tijdens lessen of via WhatsApp. Hierdoor konden we keuzes uitleggen aan elkaar en werden fouten eerder ontdekt.
(foto GitHub repository of pull request overzicht)

### Communicatie en elkaar helpen
Tijdens het project was er veel onderlinge communicatie over zowel ontwerp- als technische keuzes. Wanneer iemand vastliep, probeerden we eerst samen naar het probleem te kijken.
We hielpen elkaar bijvoorbeeld bij:
* Git problemen
* koppelingen tussen frontend en backend
* styling of layout vragen

Door actief feedback te vragen aan elkaar bleef iedereen betrokken bij het project en konden we sneller verder werken.

### Reflectie op samenwerken
* Wat ging goed:
* duidelijke communicatie binnen het team
* samen bespreken van pull requests
* elkaar helpen bij technische problemen
* gezamenlijk verantwoordelijkheid nemen voor de codebase

### Wat kan beter:
* eerder een vaste taakverdeling maken
* vaste momenten plannen om voortgang te bespreken
* planning consequenter bijhouden

## 6. Professioneel & Georganiseerd Ontwerpen
Structuur en planning binnen het project
Tijdens het project hebben we geprobeerd zo georganiseerd mogelijk te werken, omdat we met meerdere developers tegelijk aan dezelfde website werkten. Om overzicht te houden gebruikten we GitHub als centrale plek voor de code, planning en samenwerking.
Binnen GitHub maakten we gebruik van:
een gezamenlijke repository;
branches om apart aan features te werken;
pull requests om wijzigingen eerst te controleren voordat ze werden samengevoegd;
GitHub Projects om taken en voortgang bij te houden.
Hier hielden we bij welke onderdelen nog gebouwd moesten worden en wie waar mee bezig was. Hierdoor werd duidelijk wat de volgende stappen waren binnen het project.
(foto GitHub Projects bord / planning)
Werken volgens een ontwikkelproces
Het project verliep in verschillende fases:
Oriëntatie – idee bepalen en functionaliteiten bedenken
Ontwerp – wireframes en Hi-Fi prototype maken in Figma
Uitwerking – frontend en backend bouwen
Testen & verbeteren – bugs oplossen en functionaliteiten controleren
Door deze stappen te volgen bleef het project overzichtelijk en wist iedereen waar we ons in het proces bevonden.
Belangrijke keuzes en resultaten werden vastgelegd in:
Figma ontwerpen;
Git commits;
pull requests;
de wiki.
Hierdoor is het ontwikkelproces achteraf goed terug te zien.
(foto commit geschiedenis GitHub)
Eigen verantwoordelijkheid
Binnen deze structuur was ik zelf verantwoordelijk voor het Artists CMS en meerdere frontend pagina’s. Ik zorgde ervoor dat mijn onderdelen netjes geïntegreerd werden in het project en dat mijn code geen bestaande functionaliteiten brak.
Ik heb geleerd dat professioneel werken niet alleen gaat over programmeren, maar ook over:
overzicht houden;
afspraken volgen;
en je werk goed documenteren.

## 7. Onderzoekend & Vakkundig Ontwerpen
Tijdens dit project heb ik geprobeerd om bewust na te denken over de keuzes die ik maakte. Backend development was voor mij nieuw, dus ik moest veel uitzoeken en leren tijdens het maken van het project.
Als ik ergens niet uitkwam, zocht ik eerst zelf informatie op in documentatie of tutorials. Daarna probeerde ik verschillende oplossingen uit om te kijken wat werkte. Wanneer ik nog twijfelde, besprak ik dit met mijn teamgenoten om samen tot een goede oplossing te komen.
Ook bij het ontwerp heb ik gekeken naar hoe de website duidelijk en overzichtelijk kon blijven voor de gebruiker. Ik heb geprobeerd belangrijke onderdelen goed zichtbaar te maken en voldoende witruimte te gebruiken zodat alles rustig oogt.
Binnen het team hadden we afspraken over hoe we code schrijven, zoals duidelijke naamgeving en een vaste structuur. We gebruikten ESLint om fouten sneller te zien en onze code netjes en consistent te houden.
Door dit project heb ik geleerd om niet zomaar iets te maken, maar eerst na te denken over hoe en waarom iets werkt. Vooral omdat dit mijn eerste keer backend was, heb ik veel nieuwe dingen ontdekt en uitgeprobeerd.