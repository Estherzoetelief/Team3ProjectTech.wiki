##  A. Oriënteren en begrijpen 

Door mijn vermogen om te oriënteren en te begrijpen te combineren, kon ik effectief bijdragen aan het ontwerpen en ontwikkelen van onze applicatie. Ik heb mijn kennis en begrip van relevante technologieën toegepast om solide code te schrijven en creatieve oplossingen te bedenken voor uitdagingen die zich tijdens het project voordeden


### Git & GitHub:
Om samen te kunnen werken met mijn groepje maakte we gebruik van GitHub. In de eerste weken was het even zoeken, maar na een beetje onderzoek en gebruik kwam ik al snel achter alles. 

Git is een free en open source version control system: The management of changes to documents.

### Terms
Directory - Folder
Terminal - interface where you can put in text commands
CLI - Text commands
cd - Change directory / folder
Repository - Project or the folder place where the project is kept
Github - A website to host your repositories online, handig voor samenwerkingen of om je portfolio te laten zien

### Git Commands 
clone - Bring a repository that is hosted somewhere like Github into a folder on your local machine
add - Track your files and changes in Git
commit - Save your changes in Git
push - Upload Git commits to a remote repo, like Github
pull - Download changes from remote repo to your local machine, the opposite of push.

Deze afbeelding heeft mij het proces van git commands nog beter laten begrijpen: 

<img width="793" alt="Scherm­afbeelding 2024-02-09 om 11 51 47" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/4a714427-70b4-4442-87ac-606ab7338d81">

### Libraries 
Ik heb tijdens dit project ook voor het eerst kennis gemaakt met libaries. Met alle oefeningen die we hebben gekregen tijdens de eerste paar lessen begon ik het al een stuk beter te begrijpen. Deze notities had ik erover gemaakt:
Les 1 week 4
Libaries importeren doe je via de <script> tag ONDERAAN het html bestand.

**Drag & drop library: **
<script src="https://cdn.jsdelivr.net/npm/sortablejs@latest/Sortable.min.js"></script>
<img width="356" alt="Scherm­afbeelding 2024-03-04 om 10 36 40" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/cadd72a6-a2ff-486e-91fa-a4df5da303a1">
Hier selecteer je de hele lijst en NIET een losse list-element!
Wanneer je de “ghost” of andere dingen wilt aanpassen, moet je de klas toevoegen aan de css en deze ook in het javascript object zetten:
Op GitHub staan deze gegevens: [klik hier](https://github.com/SortableJS/Sortable)

Javascript:
<img width="356" alt="Scherm­afbeelding 2024-03-04 om 11 00 42" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/868cc558-a0bc-4787-8ce9-856fb27eb09b">
Css:
<img width="356" alt="Scherm­afbeelding 2024-03-04 om 11 02 14" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/65609797-ee70-44e0-81ac-7042524d5642">
Aan deze oefeningen heb ik veel gehad, want ik heb later in onze applicatie ook regelmatig gebruik gemaakt van een library.

### GSAP library
 Ik heb kennis gemaakt met de GSAP (GreenSock Animation Platform) library door zelfstudie en het raadplegen van online bronnen zoals documentatie en tutorials. Nadat ik vertrouwd raakte met de basisprincipes van GSAP, heb ik deze library toegepast in onze code om meer geavanceerde animaties te creëren en de gebruikerservaring te verbeteren.

In onze applicatie heb ik de ScrollTrigger-plugin gebruikt om boeiende scroll-animaties te creëren. Ik heb deze scroll-trigger toegepast op de letters die worden ingeladen door Esther’s GSAP animaties. Door GSAP te integreren in onze code, konden we complexe animaties met relatief eenvoudige JavaScript-code implementeren, waardoor de applicatie een professionele uitstraling kreeg en de gebruikerservaring werd verrijkt.

Mijn ervaring met GSAP heeft me geholpen om mijn vaardigheden op het gebied van animatie en interactieontwerp te verbeteren, waardoor ik meer creatieve mogelijkheden heb om onze applicatie te verfraaien en te optimaliseren.
<img width="1012" alt="Scherm­afbeelding 2024-04-07 om 21 12 52" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/f8849d17-7498-4701-be0a-31c69706cb6a">

## B. Verbeelden en conceptualiseren

Onze applicatie is voor designers. We hebben daarom gekozen platform te maken waar mensen hulp kunnen aanbieden en hulp kunnen krijgen. Om te voldoen aan de eisen van de eindgebruikers hebben we de volgende job stories opgemaakt:

### Onderzoek Gebruikerseisen
Voor mijn eigen component: de “find requests page” & “create request page” ben ik gaan onderzoeken wat relevante informatie is om te gebruiken wanneer de gebruiker een request wil aanmaken.

Ik heb eens een “closer ook” genomen naar onze gebruikers: de designers, en kwam op deze eigenschappen: 
* Type verzoek: Grafisch ontwerp, illustratie, branding, etc.
* Deadline: Duidelijke vaststelling van wanneer het werk voltooid moet zijn.
* Projectbeschrijving: Gedetailleerde beschrijving van het project en de vereisten.
* Stijlvoorkeuren: Gewenste stijl, kleurenpalet, lettertypen, etc
* Duur: Hoelang het project gaat duren
* Budget: Indicatie van het beschikbare budget voor het project

Nadat ik deze informatie had gevonden begon het ontwerp proces in Figma. Met mijn team heb ik overlegd dat de layout van de request pagina eruit ziet als bijvoorbeeld op marktplaats, die gebruik maakt van een kaart layout, gecentreerd in het scherm. Hier kunnen de gebruikers  dan makkelijk doorheen bladeren en filters toepassen waar nodig is. Deze pagina wordt door de back-ender Niels dynamisch gemaakt.

Ik begon met het maken van schetsen en wireframes om de algemene lay-out van de pagina te bepalen. Hierbij heb ik de kaartlayout centraal gesteld en nagedacht over hoe gebruikers door de verzoeken kunnen bladeren en filters kunnen toepassen. Wat ook erg van belang was, was dat het visueel heel sterk over zou komen. Daarom heb ik er voor gekozen om de afbeeldingen die de gebruikers bij hun requests kunnen voegen die in een collage te voegen. (Zie afbeelding). Hierdoor werd het op visuele gebied extra aantrekkelijk.

<img width="795" alt="Scherm­afbeelding 2024-04-07 om 15 38 04" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/dd40287e-6ce1-4af7-a522-4ce79963d69c">

## Scrollabe Text Fields:
De keuze om scrollbare tekstvelden toe te voegen aan de "request-card" is gericht op het optimaliseren van de gebruikerservaring, vooral voor situaties waarin de beschrijvende tekst van projecten aanzienlijk lang kan zijn. Door deze scrollbare tekstvelden toe te passen, kunnen gebruikers alle informatie over een project bekijken zonder dat het de hele beschikbare ruimte op het scherm in beslag neemt. Dit helpt om de interface overzichtelijk te houden en maakt efficiënt gebruik van de beschikbare ruimte op het scherm, waardoor de gebruikerservaring wordt verbeterd. Gebruikers kunnen gemakkelijk door de lange tekst navigeren met behulp van de scrollbalken, waardoor ze toegang hebben tot alle details van het project zonder dat dit ten koste gaat van de bruikbaarheid van de interface.

Deze benadering draagt bij aan een gebalanceerd ontwerp dat zowel volledige informatie biedt als een heldere en georganiseerde interface behoudt.





