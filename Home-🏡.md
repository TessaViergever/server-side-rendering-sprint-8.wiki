# Leertaak: Server-Side Rendering🌐

## Inhoudsopgave
* [Opdracht criteria ✅](https://github.com/TessaViergever/server-side-rendering-sprint-8/wiki/Home-%F0%9F%8F%A1#opdracht-criteria-)
* [Analyseren 🔍](https://github.com/TessaViergever/server-side-rendering-sprint-8/wiki/Home-%F0%9F%8F%A1#analyseren-)
* [Ontwerpen ✏️](https://github.com/TessaViergever/server-side-rendering-sprint-8/wiki/Home-%F0%9F%8F%A1#ontwerpen-%EF%B8%8F)
* [Bouwen 🔨](https://github.com/TessaViergever/server-side-rendering-sprint-8/wiki/Home-%F0%9F%8F%A1#bouwen-)
* [Integreren ♾](https://github.com/TessaViergever/server-side-rendering-sprint-8/wiki/Home-%F0%9F%8F%A1#integreren-)
* [Testen 🩺](https://github.com/TessaViergever/server-side-rendering-sprint-8/wiki/Home-%F0%9F%8F%A1#testen-)

# 

### Opdracht criteria ✅

De **focus** van deze sprint: het maken van een opdracht voor een opdrachtgever, leren hoe je op de server data kunt laden en presenteren.<br>
Het **doel** van deze opdracht: Je leert hoe je server-side data kunt gebruiken voor het maken van een website.

**Voor deze leertaak gelden de gedragscriteria:**
<br>
<br>
_C: Je luistert en vraagt door, neemt wat een ander zegt serieus_<br>
_C: Je kan ontwerpkeuzes, eigen ideeën en producten begrijpelijk overbrengen aan belanghebbenden_<br>
_P: Je combineert aangeboden principes en conventies op het gebied van frontend, interface design en vormgeving om een passende oplossing voor een opdrachtgever te realiseren_

**Deze opdracht is ✅ als:**

 _✅Je hebt een website ontworpen en gemaakt met Node, Express en EJS en een REST API_<br>
 _✅Je website is online gepubliceerd_<br>
 _✅Je hebt je proces bijgehouden in de wiki_<br>
 _✅Je toont aan dat je in de analysefase verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren_<br>
 _...Je toont aan dat je in de ontwerpfase verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet bouwen_<br>
 _✅Je toont aan dat je in de bouwfase verschillende server-side en client-side methoden en technieken hebt ingezet om het ontwerp te realiseren_

# 

### Analyseren 🔍

De Analysefase gaat om grip krijgen op een taak door het voeren van een gesprek met de opdrachtgever, schrijven van een debriefing, inventarisatie van bestaande informatie, interface audit, interface inventory, planning, maken van een todo lijst en bepalen van definitions of done.

✔ ~~Kies User Story~~ ➜ Als buurtbewoner wil ik meer informatie over een stekje kunnen lezen, om te kunnen overwegen of ik het stekje wil ruilen<br>
✔ ~~Welke content staat al in REST API?~~ ➜ Voorbeeld stekje (https://api.buurtcampus-oost.fdnd.nl/api/v1/stekjes)<br>
✔ ~~Relevant studentenwerk semester 1 bekijken~~<br>
✖ Briefing/debriefing ➜ niet gedaan, niet aanwezig bij gesprek met opdrachtgever<br>
✔ ~~Inrichten ontwikkelomgeving: Fork + clone leertaak~~ (06-03-'23)<br>
✔ ~~Installeer de Node ontwikkelomgeving + installeer packages | Maak nodige Node server files + folders aan~~ ➜ (12-03-23) gelukt na error module_not_found app.js<br>
* Test de Node server: JSON v/d REST API fetchen + loggen

<img width="600" alt="error in vsc module-not-found" src="https://user-images.githubusercontent.com/112861180/230631809-735eed2d-80f3-41d0-9eda-2012fd02a073.png">
<br>
error in VSC: module_not_found.
<br>
<br>
<img width="600" alt="trying npm install in vsc prompt" src="https://user-images.githubusercontent.com/112861180/230631757-5c9e5d8a-494b-49b6-a412-23a14655ae74.png">
<br>
In VSC de help optie gevolgd, geen succes. Online naar oplossingen gezocht, zoals de tip van Stackoverflow: probeer npm install nogmaals, geen succes. Na lang zelf puzzelen heb ik online contact gezocht met een docent. Die had de oplossing: mijn document heet server.js, de package.json verwees naar app.js. Die twee moeten overeen komen anders krijg je de melding dat de module not found is. 
<br>
<br>
Op 06-03-23 de leertaak onderzocht (presentatie slides bekeken, instructies gelezen). Contact opgenomen met klasgenoten over de opdracht (welke opdrachtgever?/heb ik iets gemist?). De (de)briefing heb ik gemist, deze heb ik nagelezen van een klasgenoot zodat het duidelijk is wat de opdracht is. De opdrachtgever ben ik mee bekend uit semester 1 (Buurtcampus Oost - project Plant Swap). 

#

### Ontwerpen ✏️

* Idee-schetsen, wireframes en wireflows 
* Content analyseren 
* Welke semantische HTML elementen nodig?
* Hoe layout in CSS maken?
* Welke JS + CSS voor interacties/animaties
* Schets user story in wireframe/wireflow
* Bepaal breakpoints
* Breakdownschets + welke elementen statisch/dynamisch + welke delen in partials opdelen

#

### Bouwen 🔨

* Server-side: Node, Express & EJS 
* Client-side: HTML, CSS of JS (responsive + interactive)

Ik heb gewerkt in Node met Express framework. De HTML staat in EJS bestanden. De footer en header staan in partials zodat deze slechts op een plek aangepast hoeven worden (en niet los op elke pagina).

Geprobeerd om mijn code uit sprint 5 gedeeltelijk over te nemen maar wel mee te nemen wat ik heb geleerd in de tussentijd (bijv ook naar mijn issues gekeken van sprint 5 voor ik klakkeloos dingen ging overnemen). De opdrachtgever vond de carousel met buurtbewoners leuk, dus die wilde ik erin houden maar heb deze wel aangepast. Zo heb ik de lorem ipsum tekst weggehaald. Ook heb ik social media icons gebruikt ipv emoji's. Verder heb ik wat met de kleuren gespeeld.
<br>
<br>
Sprint 5 footer social media icons:
<br>
<img width="500" alt="sprint 5 emoji's in footer als social media icons" src="https://user-images.githubusercontent.com/112861180/230636092-8b13c5ca-f931-4409-9230-a6c6b2a7ed34.png">
<br>
<br>
In sprint 8 heb ik icons gebruikt voor de social media in de footer. Dit staat een stuk professioneler vind ik. 
<br>
<img width="500" alt="nieuwe social media icons in footer" src="https://user-images.githubusercontent.com/112861180/230636099-00cc3ff5-ab08-4586-b3f3-d7042cd05bd7.png">
<br>
<br>
Sprint 5: lorem ipsum tekst boven de carousel. 
<br>
<img width="500" alt="tekst boven carousel in sprint 5 nog lorem ipsum" src="https://user-images.githubusercontent.com/112861180/230636115-fb36f071-4600-4ff6-bc5c-f91c2a0058ce.png">
<br>
<br>
In sprint 8 heb ik een echte tekst gebruikt voor boven de carousel, dat ziet er een stuk netter uit. 
<br>
<img width="500" alt="in sprint 8 nieuwe echte tekst boven carousel" src="https://user-images.githubusercontent.com/112861180/230636128-922e6732-43d3-4751-acd5-46e704130781.png">


#

### Integreren ♾

✔Pagina publiceren cyclic.sh<br>
✔Git commits

<img width="600" alt="website succesvol gepubliceerd via cyclic" src="https://user-images.githubusercontent.com/112861180/230634849-9b53c9b7-e229-48aa-a99e-277dd7ebf914.png">
<br>
🌐 https://kind-fish-turtleneck-shirt.cyclic.app (edit: in sprint 9 offline gehaald wegens limiet op cyclic)


#

### Testen 🩺

* code/design reviews -> in W2 klasgenoten vragen (in W1 nog geen code/koppeling) ✖
* user tests ✖
* toegankelijkheid (Lighthouse + handmatig) ✖
* documenteren + evt. extra iteratie 

<br>
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">