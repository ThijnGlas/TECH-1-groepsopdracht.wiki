# Intro
In deze wiki beschrijf ik mijn ontwikkeling tijdens het project Tech. Tijdens dit project heb ik samen met mijn team gewerkt aan een website voor CENDO, een house-evenementenorganisatie in Noord-Holland.

In deze wiki laat ik zien hoe ik de verschillende competenties heb toegepast binnen mijn proces, van onderzoek en conceptontwikkeling tot realisatie en evaluatie.

Binnen het team nam ik een leidende rol aan. Ik was verantwoordelijk voor het beheren van de GitHub-repository, waaronder het mergen van pull requests en het oplossen van mergeconflicten. Daarnaast heb ik meerdere pagina’s ontwikkeld en gewerkt aan de backend.

---

# Oriënteren en begrijpen

Tijdens de eerste paar weken zijn wij begonnen met bepalen wat voor website wij gingen maken. Wij hebben toen de volgende 3 ideeën bedacht:
1. Website voor een house feest waar je verschillende feesten op hebt waar je uit kan kiezen.
2. Een promoter website waar je kan inloggen en door middel van reposten kan je dan kortingen / gastenlijsten krijgen.
3. Website waardoor je kan zien waar mensen zitten te pilsen.

Uiteindelijk hebben wij gekozen voor de eerste website, omdat deze het beste aansloot bij de behoeften van de gebruiker en technisch haalbaar was binnen de beschikbare tijd. Wij hebben toen onderzoek gedaan naar verschillende concurrenten en de functies die wij dachten nodig te hebben. Hierbij viel op dat veel websites gebruik maken van filters, overzichtelijke eventpagina’s en duidelijke call-to-actions zoals tickets kopen.

We hebben daarna onderzoek gedaan naar de gebruikersbelangen, we hebben onderzocht naar wat 2 verschillende gebruikers nodig zouden hebben van ons product. De feestganger heeft behoefte aan snel overzicht, filters en duidelijke informatie over evenementen.
De eigenaar wil juist eenvoudig evenementen kunnen toevoegen en beheren. De gebruikers die we hebben onderzocht zijn "de feestganger" en "eigenaar". Verder hebben we nog Job stories gemaakt van de verdere eisen, deze staan in de team wiki.

---

# Conceptualiseren & verbeelden

Op basis van deze job stories ben ik ideeën gaan ontwikkelen voor het concept. Hierbij heb ik nagedacht over hoe zowel de gebruiker als de beheerder (CMS) het systeem zouden gebruiken. 

Voor het CMS heb ik verschillende ideeën bedacht voor hoe we evenementen en gebruikers konden weergeven. Uiteindelijk heb ik gekozen voor een simpele maar duidelijke tabelweergave. Deze keuze heb ik gemaakt omdat een tabel overzichtelijk is, makkelijk schaalbaar en goed aansluit bij de behoeften van de beheerder om snel informatie te kunnen bekijken en beheren.

(foto van CMS tabel)

Verder heb ik rekening gehouden met de gebruikersbelangen als het gaat om de huisstijl. Hierbij heb ik gebruik gemaakt van visuele hiërarchie, zodat belangrijke elementen zoals titels en knoppen meer opvallen.

Ook heb ik nagedacht over de database structuur. Zo heb ik gekozen voor een aparte locaties collectie, zodat locaties herbruikbaar zijn en we hier later eenvoudig op kunnen filteren binnen evenementen.

Daarnaast heb ik een oplossing bedacht voor het toevoegen van een line-up. Door gebruik te maken van een array konden meerdere artiesten eenvoudig worden toegevoegd zonder dat de database structuur aangepast hoefde te worden.

(foto van lineup code)

---

# Prototypen & uitwerken

Nadat het concept was bepaald, ben ik dit gaan uitwerken tot een werkend prototype. In eerste instantie werkten we met HTML in plaats van EJS, omdat we nog niet bekend waren met partials. Uiteindelijk heb ik hier verder onderzoek naar gedaan door vragen te stellen aan de docent en zelf online research te doen. 

Hieruit bleek dat het gebruik van EJS-partials efficiënter is, omdat herbruikbare onderdelen zoals headers en footers gemakkelijker beheerd kunnen worden. Daarom heb ik alle bestaande pagina’s omgezet naar EJS en geïmplementeerd met partials.

(foto van header partial)

Binnen ons team hebben we een werkwijze afgesproken waarbij we eerst de frontend per pagina ontwikkelden en daarna pas de backend toevoegden. Deze aanpak zorgde ervoor dat we eerst een duidelijk visueel overzicht hadden voordat we de functionaliteit toevoegden.

---

## Events pagina

Bij de events pagina heb ik de filter functie gebouwd. 

Hierbij heb ik ervoor gezorgd dat:
- de filters werken op basis van data uit de database  
- de geselecteerde filters blijven staan  
- de events dynamisch gefilterd worden  

In het begin liep ik tegen problemen aan omdat de data niet goed overeenkwam (bijvoorbeeld stad vs locatie naam). Hierdoor werkte de filter niet goed. Door dit te debuggen heb ik geleerd hoe belangrijk het is om de juiste data met elkaar te vergelijken.

---

## CMS Events pagina (AJAX search)

Op de CMS events pagina heb ik een live search gebouwd met AJAX.

Hierbij heb ik geleerd:
- hoe fetch werkt  
- hoe je data ophaalt zonder de pagina te refreshen  
- hoe je resultaten direct toont aan de gebruiker  

Dit zorgde voor een betere gebruikerservaring omdat je direct resultaten ziet terwijl je typt.

(foto van ajax search)

---

## Problemen en leerpunten

Tijdens het ontwikkelen liep ik tegen meerdere problemen aan zoals:
- MongoDB connectie errors  
- .env fouten  
- EJS variabelen die niet bestonden  
- merge conflicts  

Door deze problemen zelf op te lossen ben ik beter geworden in debuggen en begrijp ik beter hoe frontend en backend samenwerken.

---

# Samen ontwerpen

Tijdens het project hebben we intensief samengewerkt als team. We maakten gebruik van GitHub om samen aan de code te werken en overzicht te houden.

Binnen het team had ik een leidende rol. Ik hield mij bezig met het mergen van pull requests en het oplossen van mergeconflicten. Dit was in het begin lastig, maar door het vaker te doen ben ik dit beter gaan begrijpen.

We bespraken pull requests samen tijdens de les en via WhatsApp. Hierdoor konden we keuzes uitleggen en fouten sneller ontdekken.

Ook hielpen we elkaar bij problemen. Wanneer iemand vastliep, keken we samen naar de code. Dit zorgde ervoor dat we sneller oplossingen vonden en van elkaar leerden.

---

# Professioneel & georganiseerd ontwerpen

Om het project gestructureerd te laten verlopen, hebben we GitHub gebruikt als centrale plek voor onze code en documentatie.

We werkten met:
- branches  
- pull requests  
- duidelijke taakverdeling  

Ook maakten we gebruik van GitHub Projects om taken bij te houden.

(foto van github project board)

Hierdoor bleef het project overzichtelijk en wist iedereen wat hij moest doen.

---

# Vakkundig en onderzoekend ontwerpen

Tijdens het project hebben we gewerkt met code standaarden zoals:
- camelCase  
- consistente structuur  

Ik heb ESLint geïnstalleerd om fouten te voorkomen en de code consistent te houden.

(foto van eslint)

Daarnaast heb ik rekening gehouden met:
- visuele hiërarchie  
- gebruiksvriendelijkheid  
- duidelijke structuur  

---

# Feedback

## Feedback aan Fin
**Top:** Fin levert goed werk en voert zijn taken netjes uit. De kwaliteit van wat hij oplevert is sterk en draagt goed bij aan het project.

**Tip:** Het zou fijn zijn als Fin zijn werk vaker pusht en het team op de hoogte houdt van wat hij heeft gedaan. Zo blijft de samenwerking duidelijk en overzichtelijk.

---

## Feedback aan Thijn
**Top:** Tijdens de lessen neem je een actieve rol in het plannen van het werk en het verdelen van taken. Hierdoor weet iedereen wat er gedaan moet worden en verloopt de samenwerking gestructureerd.

**Tip:** Probeer naast het verdelen van taken ook regelmatig te checken of iedereen op schema ligt en of iemand hulp nodig heeft. Zo blijft het team nog beter samenwerken.

---

## Feedback aan Ruben
**Top:** Je werkt ideeën van teamgenoten netjes en duidelijk uit. De uitwerking is verzorgd en draagt goed bij aan het eindresultaat.

**Tip:** Probeer vaker zelf initiatief te nemen binnen het project, bijvoorbeeld door zelf met ideeën te komen of taken op te pakken. Zo draag je nog actiever bij aan het teamproces.

---

# Afsluiting

Tijdens dit project heb ik mij vooral ontwikkeld in backend development met Node.js en MongoDB.

Ik heb geleerd hoe:
- filters werken met database data  
- AJAX werkt voor live search  
- frontend en backend samenwerken  

Daarnaast heb ik veel geleerd over samenwerken met GitHub en het oplossen van technische problemen.

In het begin vond ik backend lastig, maar door veel te oefenen en fouten op te lossen begrijp ik nu beter hoe alles werkt.