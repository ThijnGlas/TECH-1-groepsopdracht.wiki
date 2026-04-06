# Intro
In deze wiki beschrijf ik mijn ontwikkeling tijdens het project Tech. Tijdens dit project heb ik samen met mijn team gewerkt aan een website voor CENDO, een house-evenementenorganisatie in Noord-Holland.

In deze wiki laat ik zien hoe ik de verschillende competenties heb toegepast binnen mijn proces, van onderzoek en conceptontwikkeling tot realisatie en evaluatie.

Binnen het team had ik geen officiële leidende rol, maar ik was wel één van de meest actieve leden. Ik werkte consistent aan het project en hield mij aan de afspraak om dagelijks mijn werk te pushen naar GitHub. Daarnaast zorgde ik ervoor dat ik altijd contact opnam met mijn team wanneer iets niet duidelijk was, zodat problemen snel opgelost konden worden.

Ook heb ik meerdere pagina’s ontwikkeld en gewerkt aan de backend van de website.


# Oriënteren en begrijpen

Tijdens de eerste paar weken zijn wij begonnen met bepalen wat voor website wij gingen maken. Wij hebben toen de volgende 3 ideeën bedacht:
1. Website voor een house feest waar je verschillende feesten op hebt waar je uit kan kiezen.
2. Een promoter website waar je kan inloggen en door middel van reposten kan je dan kortingen / gastenlijsten krijgen.
3. Website waardoor je kan zien waar mensen zitten te pilsen.

Uiteindelijk hebben wij gekozen voor de eerste website, omdat deze het beste aansloot bij de behoeften van de gebruiker en technisch haalbaar was binnen de beschikbare tijd. Wij hebben toen onderzoek gedaan naar verschillende concurrenten en de functies die wij dachten nodig te hebben. Hierbij viel op dat veel websites gebruik maken van filters, overzichtelijke eventpagina’s en duidelijke call-to-actions zoals tickets kopen.

We hebben daarna onderzoek gedaan naar de gebruikersbelangen, we hebben onderzocht naar wat 2 verschillende gebruikers nodig zouden hebben van ons product. De feestganger heeft behoefte aan snel overzicht, filters en duidelijke informatie over evenementen.
De eigenaar wil juist eenvoudig evenementen kunnen toevoegen en beheren. De gebruikers die we hebben onderzocht zijn "de feestganger" en "eigenaar". Verder hebben we nog Job stories gemaakt van de verdere eisen, deze staan in de team wiki.



# Conceptualiseren & verbeelden

Op basis van deze job stories zijn mijn team en ik samen ideeën gaan ontwikkelen voor het concept. Hierbij hebben we nagedacht over hoe zowel de gebruiker als de beheerder (CMS) het systeem zouden gebruiken.

Voor het CMS hebben we samen verschillende ideeën bedacht voor hoe we evenementen en gebruikers konden weergeven. Uiteindelijk hebben we gekozen voor een simpele maar duidelijke tabelweergave. Deze keuze hebben we gemaakt omdat een tabel overzichtelijk is, makkelijk schaalbaar en goed aansluit bij de behoeften van de beheerder om snel informatie te kunnen bekijken en beheren.

<img width="816" height="528" alt="Scherm­afbeelding 2026-04-02 om 16 36 32" src="https://github.com/user-attachments/assets/ccda5418-212d-4233-abfd-fc0c3dd0ff36" />

<img width="816" height="528" alt="Scherm­afbeelding 2026-04-02 om 16 37 00" src="https://github.com/user-attachments/assets/a5398042-aee7-4d51-9982-faf4cb22ceab" />

<img width="816" height="528" alt="Scherm­afbeelding 2026-04-02 om 16 37 46" src="https://github.com/user-attachments/assets/f2758ea8-4ba6-482d-82bb-1bc4239d2981" />

<img width="816" height="528" alt="Scherm­afbeelding 2026-04-02 om 16 38 18" src="https://github.com/user-attachments/assets/0fefeb62-85d0-45b8-9e85-90df13c1804e" />

<img width="816" height="528" alt="Scherm­afbeelding 2026-04-02 om 16 38 57" src="https://github.com/user-attachments/assets/95fce3b0-c136-4818-9d33-561ee815ef3a" />

Ik had daarnaast ook een eigen inspiratie board gemaakt met wat voor opties er waren om de evenementen te laten zien. En 2 variaties gemaakt van de evenementen pagina zodat mijn team en ik meer konden kiezen welke het meest gepast was. 
<img width="754" height="258" alt="Scherm­afbeelding 2026-04-06 om 22 59 48" src="https://github.com/user-attachments/assets/f0535adf-3a80-4498-8cfe-f399bd1b9877" />
<img width="1024" height="1536" alt="Cendo Event page" src="https://github.com/user-attachments/assets/b50a7744-fafc-415c-a8f3-ecfc5bf17248" />
<img width="1024" height="1536" alt="Cendo Event Page2" src="https://github.com/user-attachments/assets/f34780dc-0431-4b37-ae39-e235062483e9" />



# Prototypen & uitwerken

Nadat het concept was bepaald, ben ik dit gaan uitwerken tot een werkend prototype. In eerste instantie werkten we met HTML in plaats van EJS, omdat we nog niet bekend waren met partials. Uiteindelijk heb ik hier verder onderzoek naar gedaan door vragen te stellen aan de docent en zelf online research te doen. 

Hieruit bleek dat het gebruik van EJS-partials efficiënter is, omdat herbruikbare onderdelen zoals headers en footers gemakkelijker beheerd kunnen worden. Daarom heb ik alle bestaande pagina’s omgezet naar EJS en geïmplementeerd met partials.

(foto van header partial)

<img width="297" height="94" alt="Scherm­afbeelding 2026-04-02 om 16 42 06" src="https://github.com/user-attachments/assets/a9ec1b71-917c-4869-9d70-2bd18a3d9466" />



Binnen ons team hebben we een werkwijze afgesproken waarbij we eerst de frontend per pagina ontwikkelden en daarna pas de backend toevoegden. Deze aanpak zorgde ervoor dat we eerst een duidelijk visueel overzicht hadden voordat we de functionaliteit toevoegden.



## Events pagina

Bij de events pagina heb ik de filter functie gebouwd. 

Hierbij heb ik ervoor gezorgd dat:
- de filters werken op basis van data uit de database  
- de geselecteerde filters blijven staan  
- de events dynamisch gefilterd worden  

In het begin liep ik tegen problemen aan omdat de filters niet bleven staan na het refreshen van de pagina. Hierdoor moest de gebruiker steeds opnieuw een filter selecteren. Door dit op te lossen heb ik geleerd hoe belangrijk het is om geselecteerde waarden mee te geven aan de view en opnieuw te renderen.


## CMS Events pagina (AJAX search)

Op de CMS events pagina heb ik een live search gebouwd met AJAX.

Hierbij heb ik geleerd:
- hoe fetch werkt  
- hoe je data ophaalt zonder de pagina te refreshen  
- hoe je resultaten direct toont aan de gebruiker  

Dit zorgde voor een betere gebruikerservaring omdat je direct resultaten ziet terwijl je typt.

<img width="617" height="676" alt="Scherm­afbeelding 2026-04-02 om 16 28 54" src="https://github.com/user-attachments/assets/ea56c484-1008-4130-a6da-2aa6ee0cd9a5" />



## Problemen en leerpunten

Tijdens het ontwikkelen liep ik tegen meerdere problemen aan zoals:
- MongoDB connectie errors  
- .env fouten  
- EJS variabelen die niet bestonden  
- merge conflicts  

Door deze problemen zelf op te lossen ben ik beter geworden in debuggen en begrijp ik beter hoe frontend en backend samenwerken.



# Samen ontwerpen
Tijdens het project hebben we intensief samengewerkt als team. We maakten gebruik van GitHub om samen aan de code te werken en overzicht te houden.

Binnen het team had ik geen officiële leidende rol, maar ik was wel één van de meest actieve leden. Ik werkte consistent aan het project en hield mij aan de afspraak om dagelijks mijn werk te pushen naar GitHub. Daarnaast zorgde ik ervoor dat ik altijd contact opnam met mijn team wanneer iets niet duidelijk was, zodat problemen snel opgelost konden worden.

We bespraken pull requests samen tijdens de les en via WhatsApp. Hierdoor konden we keuzes uitleggen en fouten sneller ontdekken.

Ook hielpen we elkaar bij problemen. Wanneer iemand vastliep, keken we samen naar de code. Dit zorgde ervoor dat we sneller oplossingen vonden en van elkaar leerden.


# Professioneel & georganiseerd ontwerpen

Om het project gestructureerd te laten verlopen, hebben we GitHub gebruikt als centrale plek voor onze code en documentatie.

We werkten met:
- branches  
- pull requests  
- duidelijke taakverdeling  

Ook maakten we gebruik van GitHub Projects om taken bij te houden.

<img width="1119" height="629" alt="Scherm­afbeelding 2026-04-02 om 16 33 07" src="https://github.com/user-attachments/assets/83292e0b-1c64-41d2-a784-f4f02a6266bc" />

Hierdoor bleef het project overzichtelijk en wist iedereen wat hij moest doen.



# Vakkundig en onderzoekend ontwerpen

Tijdens het project hebben we gewerkt met code standaarden zoals:
- camelCase  
- consistente structuur  

Daarnaast heb ik rekening gehouden met:
- visuele hiërarchie  
- gebruiksvriendelijkheid  
- duidelijke structuur  


# Feedback

## Feedback aan Fin
**Top:** Fin levert goed werk en voert zijn taken netjes uit. De kwaliteit van wat hij oplevert is sterk en draagt goed bij aan het project.

**Tip:** Het zou fijn zijn als Fin zijn werk vaker pusht en het team op de hoogte houdt van wat hij heeft gedaan. Zo blijft de samenwerking duidelijk en overzichtelijk.



## Feedback aan Thijn
**Top:** Tijdens de lessen neem je een actieve rol in het plannen van het werk en het verdelen van taken. Hierdoor weet iedereen wat er gedaan moet worden en verloopt de samenwerking gestructureerd.

**Tip:** Probeer naast het verdelen van taken ook regelmatig te checken of iedereen op schema ligt en of iemand hulp nodig heeft. Zo blijft het team nog beter samenwerken.



## Feedback aan Ruben
**Top:** Je werkt ideeën van teamgenoten netjes en duidelijk uit. De uitwerking is verzorgd en draagt goed bij aan het eindresultaat.

**Tip:** Probeer vaker zelf initiatief te nemen binnen het project, bijvoorbeeld door zelf met ideeën te komen of taken op te pakken. Zo draag je nog actiever bij aan het teamproces.

# Zelfreflectie op gekregen feedback/tips
Een terugkerend punt in de feedback was dat ik vaker fysiek aanwezig zou moeten zijn op school, zodat ik mijn teamgenoten beter kan ondersteunen bij problemen en vragen. Ik begrijp deze feedback en zie in dat mijn aanwezigheid waardevol kan zijn, vooral wanneer anderen vastlopen en er direct hulp nodig is.

Tegelijkertijd ben ik van mening dat ik, ondanks mijn beperkte aanwezigheid op school, een consistente bijdrage heb geleverd aan het project. Ik heb mijn taken uitgevoerd en mijn team via WhatsApp op de hoogte gehouden van mijn voortgang, waardoor de samenwerking ook buiten de lessen goed bleef verlopen.

Daarnaast waren meerdere teamgenoten zelf ook niet altijd aanwezig op school en werd de lesstof niet altijd als even relevant of interessant ervaren binnen ons team. Dit heeft mogelijk ook invloed gehad op de gezamenlijke aanwezigheid.

Voor de toekomst neem ik de feedback mee om vaker fysiek aanwezig te zijn, zodat ik mijn team beter kan ondersteunen en sneller kan helpen bij problemen.


# Afsluiting

Tijdens dit project heb ik mij vooral ontwikkeld in backend development met Node.js en MongoDB.

Ik heb geleerd hoe:
- filters werken met database data  
- AJAX werkt voor live search  
- frontend en backend samenwerken  

Daarnaast heb ik veel geleerd over samenwerken met GitHub en het oplossen van technische problemen.

In het begin vond ik backend lastig, maar door veel te oefenen en fouten op te lossen begrijp ik nu beter hoe alles werkt.