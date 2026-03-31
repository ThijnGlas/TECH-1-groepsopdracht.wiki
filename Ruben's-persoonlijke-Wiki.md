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
<img width="713" height="187" alt="Scherm­afbeelding 2026-03-31 om 14 57 13" src="https://github.com/user-attachments/assets/a3b58127-1c7b-4ff6-b0c8-418c671d9377" />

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
Voordat we begonnen met coderen hebben we eerst een Hi-Fi prototype gemaakt in Figma. Ik heb hier actief aan meegewerkt. Dit hielp ons enorm omdat we eerst konden zien hoe de website eruit zou gaan zien voordat we code gingen schrijven.
Ik werkte mee aan onder andere:
FAQ pagina
Huisregels pagina
Artiesten pagina
Contact pagina
Pre-register pagina
Event detail pagina
We maakten ook een huisstijlblad met kleuren, fonts en stijlafspraken. Hierdoor bleef de website overal hetzelfde aanvoelen.

<img width="641" height="480" alt="Scherm­afbeelding 2026-03-31 om 15 03 30" src="https://github.com/user-attachments/assets/ca5f52b5-797b-4053-a9be-31e00236e65b" />


Door eerst te ontwerpen wisten we:
hoe de navigatie werkte;
welke pagina’s iedereen ging bouwen;
hoe de website eruit moest zien.
Dit maakte het coderen later veel overzichtelijker.

### Idee voor de artiestenfeature
Tijdens het ontwerpen bedacht ik dat het vet zou zijn als:
je artiesten in het CMS kan toevoegen;
je daar een foto bij uploadt;
die foto verschijnt wanneer je over de naam hovert.
Zo werd backend direct gekoppeld aan design en gebruikerservaring.

### Backend Artists CMS
Dit was mijn grootste onderdeel binnen het project.
Ik heb een systeem gebouwd waarmee je artiesten kan beheren via het CMS.
Je kan:
* artiest toevoegen
* artiest aanpassen
* artiest verwijderen
* Elke artiest heeft een naam en een foto.
* Foto uploaden
* Voor het uploaden van foto’s gebruikte ik Multer. Dit zorgt ervoor dat bestanden via een formulier naar de server gestuurd kunnen worden.

<img width="716" height="486" alt="Scherm­afbeelding 2026-03-31 om 15 16 43" src="https://github.com/user-attachments/assets/5c1e056a-3eb8-47a9-be72-98ecb93ab0dd" />


### Wat er gebeurt:
de foto wordt opgeslagen in public/uploads/artists/;
elke upload krijgt een unieke naam;
het pad naar de foto wordt opgeslagen in MongoDB.
Als je een artiest bewerkt hoef je niet verplicht een nieuwe foto te uploaden. Als je dat niet doet blijft de oude gewoon bestaan.
<img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 04 19" src="https://github.com/user-attachments/assets/6e678260-bfce-4507-b97e-4b0004e3467b" />
<img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 04 57" src="https://github.com/user-attachments/assets/12c09b68-23b9-4b06-a746-e44562060f7e" />


### Routes maken
In artists.js heb ik routes gemaakt voor:
artiesten ophalen
nieuwe artiest aanmaken
artiest bewerken
artiest verwijderen
Hiervoor gebruikte ik ObjectId zodat MongoDB wist welke artiest aangepast moest worden.
Toen dit werkte voelde het voor mij alsof ik voor het eerst echt een complete backend feature had gemaakt.

### Dynamische artiestenpagina
Daarna heb ik de artiestenpagina gekoppeld aan de database.
De namen stonden niet meer hardcoded in HTML maar kwamen automatisch uit de database.
De layout:
5 artiesten per rij
puntjes tussen namen
afwisselende kleuren
Dit heb ik gemaakt met een forEach loop en index % 5.
<img width="685" height="490" alt="Scherm­afbeelding 2026-03-31 om 15 06 43" src="https://github.com/user-attachments/assets/331ddb6a-d19e-44ac-b0c1-3c392a76bed1" />

<img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 05 45" src="https://github.com/user-attachments/assets/a920a109-7316-46a0-a0a9-a920150fc7b6" />



### Hover effect en animatie
Het leukste gedeelte vond ik het hover effect.
Wanneer je over een artiestnaam gaat:
verschijnt de artiestfoto bij je muis;
volgt de foto je cursor;
komt de afbeelding soepel in beeld.
Ik gebruikte hiervoor requestAnimationFrame zodat de beweging vloeiend aanvoelt.

Ook maakte ik dat:
de actieve artiest wit wordt;
andere namen achter de foto verdwijnen;
alles netjes zichtbaar blijft met z-index.
Dit was technisch best lastig maar uiteindelijk werkte het precies zoals ik wilde.
<img width="1000" height="auto" alt="Scherm­afbeelding 2026-03-31 om 15 07 41" src="https://github.com/user-attachments/assets/0804d115-82aa-448e-8839-8f0824317963" />


## 3. Prototypen & Uitwerken
### Frontend pagina’s bouwen
Na het prototype zijn we begonnen met coderen. Ik heb meerdere pagina’s gebouwd en gestyled.
In het begin gebeurde het een keer dat ik een pagina maakte die Tin ook al had gebouwd. Omdat hij niet in de les was wist ik dat niet. Daarna hebben we afgesproken dat iedereen zijn naam boven een Figma-pagina zette zodat duidelijk was wie wat deed.
Dat was een goede les in samenwerken en plannen.
(foto van eerste gecodeerde pagina)

### Werken met partials
Ik zat alleen in de les zonder teamgenoten, en ik er echt niet uit hoe dit kon, maar ik kon het ook niet aan me teamgenoten vragen. Toen heb ik hulp gevraagd aan Ivo. Ik had namelijk een probleem bij een pagina, we hebben namenlijk partials gemaakt voor de header en footer, zodat als we iets wilde aanpassen aan de header en footer we dit maar op 1 plek hoefden te doen en dus niet op elke pagina. Op een gegeven moment had ik de pre-register pagina gecodeerd. Hierbij had ik de partial code van de header in de body gezet boven de main. Op elke pagina gebruikten we dezelfde code voor de partial logisch natuurlijk maar op een pagina werkte de partial code wel, maar miste ik de hamburger button rechtsboven in de pagina. Ik vond dit gek en heb toen een aantal keer opnieuw de partial code gecheckt maar het lag niet aan de code van de partial hierin stond namelijk de wel de hamburger button. Dus er was een ander probleem maar ik kwam er zelf niet uit. En mijn teamgenoten waren ook niet aanwezig in de les, dus toen heb ik hulp gevraagd aan Ivo. Ivo ging samen met mij in de browser kijken via de inspector en hier zagen we wel door over de button heen te hoveren dat de button er wel stond maar dat deze niet zichtbaar werd. Na best een tijdje naar verschillende CSS code's te kijken kwam ook Ivo er niet direct uit, maar hij had me wel een goeie tip gegeven dat ik met /* */ code uit kon commenten en zo kon kijken in welk stukje CSS de fout zat, waardoor de hamburger button niet zichtbaar was. Zo ging ik zelf verder met steeds dingen uit commenten totdat de button zichtbaar werd. Toen werd me eindelijk duidelijk dat ik op de pre-zeg pagina een button had voor het indienen van je e-mail, en op deze button had ik een margin bottom staan, waardoor de button naar boven de header werd geschoven en zo niet zichtbaar was. dus toen heb ik voor de button waar ik deze margin-bottom wilde hebben een class gemaakt, zodat de code alleen voor die button zal gelden en hierdoor was me probleem opgelost.

## 4. Evalueren

Tijdens het ontwikkelen van mijn onderdelen heb ik regelmatig getest of alles goed bleef werken. Vooral bij het bouwen van het Artists CMS was dit belangrijk, omdat frontend, backend en database allemaal met elkaar verbonden zijn.

### Testen tijdens ontwikkeling

Ik heb mijn functionaliteiten vooral getest door zelf verschillende situaties uit te proberen, zoals:

* een artiest toevoegen met en zonder foto;
* een artiest aanpassen zonder nieuwe afbeelding te uploaden;
* controleren of artiesten correct uit de database werden opgehaald;
* kijken of de artiestenpagina automatisch werd bijgewerkt na wijzigingen.

Door dit steeds tussendoor te testen kon ik fouten snel ontdekken en oplossen voordat ze grotere problemen werden.

(foto artiest toevoegen in CMS)


### Debuggen en verbeteren

Tijdens het project liep ik tegen meerdere problemen aan. Een voorbeeld hiervan was het probleem met de header waarbij de hamburgerbutton niet zichtbaar was.

Samen met Ivo heb ik dit onderzocht via de browser inspector. Uiteindelijk bleek dat een margin-bottom van een andere button de header omhoog duwde. Door systematisch CSS uit te commenten vond ik de oorzaak.

Hierdoor leerde ik:

* problemen stap voor stap analyseren;
* niet meteen aannames doen;
* gebruik maken van developer tools.

(foto debug moment in browser inspector)


### Evaluatie van backend functionaliteit

Bij het bouwen van het Artists CMS heb ik gecontroleerd of:

* uploads correct werden opgeslagen;
* oude foto's behouden bleven bij edits;
* routes goed werkten;
* database queries geen errors gaven.

Toen alles werkte heb ik getest of de artiestenpagina automatisch data uit de database haalde in plaats van hardcoded content.

Dit bevestigde dat mijn backend en frontend goed samenwerkten.

(foto werkende artiestenpagina)


### Feedback verwerken

Tijdens feedbackmomenten kreeg ik onder andere te horen dat documentatie en de wiki belangrijker waren dan ik eerst dacht. Ik was vooral bezig met coderen en begon daardoor te laat aan mijn wiki.

Na deze feedback ben ik mijn werk beter gaan documenteren en ben ik mijn proces gaan beschrijven.


### Reflectie

Wat ging goed:

* zelfstandig testen tijdens het bouwen;
* fouten opsporen via inspect tools;
* een complete feature werkend krijgen van CMS tot frontend.

Wat kan beter:

* eerder starten met documentatie;
* vaker tussentijdse feedback vragen.


### Verbeteringen voor een volgende iteratie

Als ik het project opnieuw zou doen zou ik:

* eerder gebruikerstesten uitvoeren;
* testmomenten bewuster plannen;
* mijn werk sneller documenteren zodat evalueren makkelijker wordt.


## 5. Samen Ontwerpen
### Samenwerking
Binnen het team hebben we veel samen gewerkt aan het ontwerp voordat we begonnen met coderen. Dit hielp omdat iedereen hetzelfde beeld had van het eindresultaat.

We overlegden regelmatig over:
wie welke pagina maakte;
hoe we Git gebruikten;
hoe onderdelen aan elkaar gekoppeld werden.
Toen er Git-problemen waren met pullen en pushen moesten we samen uitzoeken hoe branches beter werkten.
(foto teamwork of GitHub repository)

### Wat goed ging:
samen ontwerpen voordat we begonnen;
elkaar helpen wanneer iets niet duidelijk was;
open communicatie binnen het team.

### Wat beter kan:
eerder duidelijke taakverdeling maken;
vaker vaste feedbackmomenten plannen.