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

### Scrollabe Text Fields:
De keuze om scrollbare tekstvelden toe te voegen aan de "request-card" is gericht op het optimaliseren van de gebruikerservaring, vooral voor situaties waarin de beschrijvende tekst van projecten aanzienlijk lang kan zijn. Door deze scrollbare tekstvelden toe te passen, kunnen gebruikers alle informatie over een project bekijken zonder dat het de hele beschikbare ruimte op het scherm in beslag neemt. Dit helpt om de interface overzichtelijk te houden en maakt efficiënt gebruik van de beschikbare ruimte op het scherm, waardoor de gebruikerservaring wordt verbeterd. Gebruikers kunnen gemakkelijk door de lange tekst navigeren met behulp van de scrollbalken, waardoor ze toegang hebben tot alle details van het project zonder dat dit ten koste gaat van de bruikbaarheid van de interface.

Deze benadering draagt bij aan een gebalanceerd ontwerp dat zowel volledige informatie biedt als een heldere en georganiseerde interface behoudt.


### Toegankelijkheid 
Ten eerste zijn AL onze webpages responsive, dit houdt  in dat ze op elk device, denk aan (tablet, iPhone, desktop goed werken).Tegenwoordig is dit een must om in je site te verwerken.

Door ook te focussen op eenvoudige navigatie, duidelijke visuele hiërarchie en gemakkelijk te begrijpen interactiepatronen, wordt de pagina toegankelijker voor een breder publiek, inclusief gebruikers met verschillende niveaus van digitale vaardigheden. Om sommige tekst velden wat duidelijker te maken heb ik met behulp van de icon liberary van https://fontawesome.com/start kleine icoontjes toe te voegen. Dit kon gemakkelijk met het ::before element.

<img width="521" alt="Scherm­afbeelding 2024-04-07 om 16 39 18" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/dd274c1d-1eb8-49f0-a3ec-0ff8624025ce">

Door een grondige analyse van de gebruikersbehoeften en een zorgvuldig ontwerpproces in Figma, ben ik erin geslaagd om een verbeterde Request Page te creëren die optimaal de gebruikersbehoeften ondersteund.

## C. Prototypen en uitwerken
Swiper Library
Ik wilde hiervoor eerst de libary van swiper [https://swiperjs.com/get-started#add-swiper-html-layout] gebruiken. Ik had me verdiept in de code en in de mogelijkheden op het gebied van de styling, maar kwam er achter dat ze toch niet hadden wat wij in Figma hadden ontworpen dus ben ik opzoek gegaan naar een ander alternatief. Dit was de code waar ik mee had geëxperimenteerd: Code voor swiper libary:
`<swiper-container init="false"> ... </swiper-container>
<script type="module">
  import { register } from 'swiper/element/bundle';

  register();

  const swiperEl = document.querySelector('swiper-container');

  const params = {
    // array with CSS styles
    injectStyles: [
      `
      :host(.red) .swiper-wrapper {
        background-color: red;
      }
      `,
    ],

    // array with CSS urls
    injectStylesUrls: ['path/to/one.css', 'path/to/two.css'],
  };
  Object.assign(swiperEl, params);

  swiperEl.initialize();
</script>
`
### One primary action per screen formulier (create a request)
Voor de Find Request Page heb ik gebruikgemaakt van het principe "one primary action per screen" om de gebruikerservaring te optimaliseren. Aangezien het formulier vrij lang is, heb ik ervoor gezorgd dat elke stap in het proces slechts één primaire actie vereist. Hierdoor wordt verwarring geminimaliseerd en wordt de focus van de gebruiker gericht op de taak die op dat moment moet worden uitgevoerd. Dit maakt het voor gebruikers gemakkelijker om door het formulier te navigeren en hun verzoeken efficiënt af te handelen. Bovendien vergroot dit de gebruiksvriendelijkheid en vermindert het potentiële fouten tijdens het invullen van het formulier.

<img width="1108" alt="Scherm­afbeelding 2024-04-07 om 17 13 57" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/4542e76e-982b-48d6-8998-9ece2e22d70c">

Hier zie je de Figma schermen die ik had ontworpen. 

Omdat dit geen losse HTML pagina’s maar 1 HTML pagina is moest ik zeker gebruik gaan maken van wat gecompliceerdere javaScript. Mijn aanpak begon met het onderzoeken van verschillende tutorials en documentatie om een goed begrip te krijgen van JavaScript en hoe het kon worden toegepast in een single-page formulier.

Na het verwerven van de nodige kennis begon ik met het vormgeven van het formulier en de verschillende secties ervan. Ik zorgde ervoor dat elke sectie van het formulier slechts één primaire actie vertegenwoordigde, zoals het invullen van een specifiek veld of het selecteren van een optie. 
Vervolgens richtte ik me op het interactiegedeelte van het formulier met JavaScript. Ik programmeerde functionaliteiten die ervoor zorgden dat gebruikers na het voltooien van een specifieke actie automatisch naar de volgende sectie van het formulier werden geleid.

<img width="605" alt="Scherm­afbeelding 2024-04-07 om 17 31 39" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/1058af0f-6fbb-4497-9c48-114bce86b459">

Dit waren de variabelen die ik bovenaan de functies had aangemaakt.
Daarna schreef ik deze kleine functies om de knoppen te laten werken:

<img width="605" alt="Scherm­afbeelding 2024-04-07 om 17 38 42" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/161093ba-8f04-4c35-8194-8036e4ed5bc4">

Naast het toepassen van het principe "one primary action per screen", heb ik ook een klikbare voortgangsbalk toegevoegd aan de Find Request Page. Deze voortgangsbalk biedt een visuele indicatie van waar de gebruiker zich bevindt in het proces van het zoeken naar verzoeken. Door op de verschillende stappen van de voortgangsbalk te klikken, kan de gebruiker eenvoudig teruggaan naar een vorige stap of direct naar een latere stap navigeren, waardoor de navigatie door het formulier nog intuïtiever wordt. Dit draagt bij aan een gestroomlijnde gebruikerservaring en verhoogt de efficiëntie bij het invullen van het formulier.

<img width="605" alt="Scherm­afbeelding 2024-04-07 om 17 15 12" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/ebbd5037-5679-4a3b-b07b-ba9b29b1cea4">

De functie voor de progressie balk kon ik nadat ik de next en prev button had laten functioneren gemakkelijk toevoegen.

<img width="755" alt="Scherm­afbeelding 2024-04-07 om 17 45 31" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/dec335a0-6c3b-4478-9e58-4efc4268ee24">

Ik heb later in de code dee vormgeving nog een beetje aangepast, want het leek me een gaaf effect om, om de active states van de progressie balk een box-shadow toe te voegen. Met de instellingen die ik heb gebruikt kregen de progress-steps een “glow-effect”. Ik heb deze styling ook op de actieve filter buttons toegepast, hierdoor heb ik consistente vormgeving over de pagina’s.

<img width="398" alt="Scherm­afbeelding 2024-04-07 om 17 47 07" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/7b5f1c97-6b0c-4d22-8a3a-b9eb40ddac89">

### Filteren ( 2 methodes )
Voor zowel de requests page als de landing page heb ik de mogelijkheid om te filteren toegevoegd.  Filters maken de pagina's toegankelijker voor een breder scala aan gebruikers doordat ze de mogelijkheid bieden om de informatie op verschillende manieren te ordenen en te presenteren. Dit vergroot de bruikbaarheid van de pagina's voor gebruikers met diverse achtergronden, voorkeuren en doelen. Ook kunnen gebruikers snel specifieke informatie vinden zonder door overbodige of irrelevante inhoud te hoeven bladeren. Dit vermindert de cognitieve belasting en versnelt het proces van het vinden van relevante content, waardoor de algehele efficiëntie van de pagina wordt verbeterd.

### Filter methode 1
Ik als front-ender had de taak op mij genomen om de filters te fixen. Ik heb twee verschillende methodes gebruikt om te kunnen filteren. De eerste methode was echter ongeschikt om te gebruiken omdat hij semantisch incorrect was.
Ik gebruikte namelijk classes op de filter items om deze vervolgens op te roepen met de javascript en de overige een class met =: “hide” te geven. Met deze methode heb ik de functie van classes dus verkeerd toegepast aangezien je deze alleen mag gebruiken voor doeleinden die met de vormgeving te maken hebben.
Dit was niet alleen de reden dat ik opzoek was naar een andere manier om te filteren, mijn docent Ivo had namelijk aangegeven dat het fijn is om met een extern JSON bestand te werken, om te filteren. Met deze feedback ben ik aan de slag gegaan om te werken aan de tweede filters methode.

Functies waarmee ik dezelfde classes vergelijk op zowel de filter-button als de filter-items. Dit deed ik dus m.b.v classes. 
<img width="610" alt="Scherm­afbeelding 2024-04-07 om 19 45 49" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/9451e9a6-8e4e-48e7-8dc9-138a96c11885">

### Filter methode 2
Ik heb de tweede optie om te kunnen filteren doorgenomen en de bijbehorende stappen doorlopen:
1. Ik ben eerst aan de slag gegaan met de data zelf te maken in een json file. (Foto JSON bestand)
2. Daarna wilde ik deze data fetchen in de html. Om dit goed te begrijpen heb ik https://youtu.be/F24tAMLoOEw?si=ZVLtbsj0_sCATwNt <= deze tutorial gekeken.
3. Toen het me gelukt was om de data van het JSON bestand netjes te fetchen, ben ik begonnen met het filter gedeelte. Ook dit heb ik onderzocht m.b.v deze video => https://youtu.be/kNbDB1a0ZwA?si=g-fuxzF8q1zzWAFS
4. Ik gebruikte eerst classes op de requests cards, maar nu heb ik het html element data-name gebruikt (ook op de buttons). 
5. Daarna heb ik een categorie in het jSON bestand gemaakt, waarop ik wil gaan filteren.
6. Met java-script heb ik de juiste functions geschreven om de gefilterde items vervolgens te laten zien met de .hide class.

<img width="759" alt="Scherm­afbeelding 2024-04-07 om 19 53 02" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/15791b1f-0643-4f1d-bf26-e7d0553dcb44">
Hier heb ik helaas wel HTML in de javascript moeten gebruiken, dus ook deze methode is niet 100% semantisch. Echter heb ik van deze methode ook veel geleerd en vind ik hem beter dan methode 1, want ik weet nu hoe ik een lokaal JSON bestand kan fetchen en deze data weer te weergeven in de HTML code.

Uiteindelijk heb ik al mijn code van de request pagina gepusht naar Niels, die vervolgens de pagina’s helemaal dynamisch & werkend heeft gemaakt. Hierdoor werkte daarna de filters niet meer, want hij had alle data uit de database gebruikt. Dus heeft hij het filter probleem aangepakt, want is alleen mogelijk met back-end kennis, waar ik niet over beschik.

Echter heb ik deze filter methode nog wel op de landing page kunnen toepassen op exact dezelfde manier.

## D. Evalueren

Het resultaat is een prototype dat voldoet aan de randvoorwaarden en de behoeften van onze gebruikers adresseert. We hebben regelmatig evaluatiesessies gehouden met belanghebbenden om te controleren of ons prototype voldoet aan de gestelde randvoorwaarden. Door gebruik te maken van de evaluatiemethode: gebruikersonderzoek hebben we waardevolle feedback verzameld over de gebruikerservaring en functionaliteit van onze applicatie.

Ook heb ik per week tijdens de feedback sessies geëvalueerd en hierop  weer door gegaan. De vragen waar ik graag feedback op wilde ontvangen waren deze:
- Hoe vind je de algehele gebruikerservaring van de applicatie?
- Is de functie voor het filteren semantisch correct?
- Hoe kunnen we onze individuele componenten samenvoegen d.m.v github.
- Is de lay-out van de site goed en overzichtelijk?
- Hoe kan ik het best mijn eigen bestanden onderverdelen qua mappen structuur.

In de volgende iteratie van ons ontwerpproces wil ik nog meer functionaliteiten toevoegen om de algehele bruikbaarheid van onze applicatie te verbeteren. Eén van de toevoegingen waar ik aan denk is een chat optie, waarmee gebruikers direct met elkaar kunnen communiceren binnen de applicatie. Dit zal de samenwerking tussen gebruikers vergemakkelijken en de mogelijkheid bieden om snel vragen te stellen of feedback te geven.



## E. Samen ontwerpen

Met Niels ( back-ender)  heb ik het meest samengewerkt als je kijkt naar de verhouding van front-end en back-end. Hij had  inhoudelijke / dynamische HTML geschreven, die informatie stuurde naar onze database gemaakt en ik heb deze vervolgens vormgegeven met leuke animaties en mooie design principes. 
We hebben in week 4 als het ware onze code geruild, want hij had Html voor mij en ik had statische “front-end code” voor hem, die hij vervolgens werkend en dynamisch maakte. Deze samenwerking verliep goed. Tijdens de lessen communiceerde we vooral en hebben we onze componenten even samen gepulled en gepusht. In de afbeelding kun je dat zien.

<img width="1012" alt="Scherm­afbeelding 2024-04-07 om 21 00 19" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/b04cd935-cb6e-43bf-bf67-7ecf8d0f51f6">

Verder heb ik ook een pagina gemaakt met Ester; de langing page. Dit was even wennen want nu moesten we echt in dezelfde bestanden gaan werken. We hebben hierom ook om advies gevraagd bij onze docent Michael en die legde ons vervolgens uit dat het het beste is om in 1 branche te werken en om te overleggen wanneer we moeten pushen en pullen. 

<img width="994" alt="Scherm­afbeelding 2024-04-07 om 21 18 49" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/fc9e3b2e-adc5-463f-9e2e-5c7a6fcc0ee9">

Over het algemeen was de samenwerking binnen ons groepje zeer positief en constructief. We slaagden erin om effectief te communiceren en onze taken te verdelen op basis van onze individuele vaardigheden. Tijdens het samenwerken met Niels, toonde ik mijn vermogen om goed te luisteren en te begrijpen wat zijn behoeften waren voor de front-end, terwijl ik tegelijkertijd mijn creativiteit en designvaardigheden gebruikte om zijn werk te versterken met visueel aantrekkelijke elementen. Mijn vermogen om feedback te geven en te ontvangen was ook een waardevolle vaardigheid die ik heb toegepast, zoals te zien was in onze soepele samenwerking en uitwisseling van code. 

Mijn samenwerking met Ester aan de landing page een leerzame ervaring waarbij ik flexibiliteit toonde door aan te passen aan een nieuwe werkwijze en nauw samen te werken om effectieve communicatie te garanderen. Mijn vermogen om advies in te winnen bij onze docent en open te staan voor suggesties voor verbetering, droeg bij aan het efficiënt oplossen van eventuele uitdagingen die zich voordeden tijdens het proces.

Binnen het team vervulde ik de rol van front-end developer en ontwerper. Mijn verantwoordelijkheden omvatten het omzetten van ontwerpen naar werkende webpagina's met behulp van HTML, CSS en JavaScript, evenals het ontwerpen van een aantrekkelijke gebruikersinterface en interactie-ervaring.

Als ontwerper was mijn rol gericht op het creëren van een aantrekkelijke en gebruiksvriendelijke gebruikersinterface. Ik heb wireframes en ontwerpen gemaakt om de visie van de applicatie te visualiseren en heb feedback verzameld van het team en belanghebbenden om het ontwerp continu te verbeteren. Mijn rol vereiste een goede communicatie en samenwerking met andere teamleden, met name met de back-end developers, om ervoor te zorgen dat onze visie consistent werd uitgevoerd en dat de applicatie voldeed aan de gestelde eisen.


## logboek
Les 2 week 4
- Meer overleggen gemaakt
- In deze les ben ik bezig geweest met de “request cards”, hiervoor ben ik begonnen met de layout van de foto’s waarvoor ik grid heb gebruikt. Ik kreeg deze eerst niet aan de praat want de width en height paste niet goed in de grid columns en rows, maar later kwam ik  er achter dat ik deze allebei op 100% moest zetten en de object-fit vervolgens op cover moest zetten.

Les 3 week 4
- Ik heb kennis gemaakt met de ::before en ::after elements voor css. Ook heb ik een externe link van fontawesome in het html bestand gestopt voor de iconen. Hiermee heb ik makkelijk iconen voor de teksten kunnen plaatsen.  Ook commit ik deze “changes” op mijn eigen branch.


Les 4 week 4
- Om de filter knoppen & dropdown menu’s te laten werken heb ik deze(link) tutorial gekeken. Ik heb dit daarna toegepast op ons eigen project en het filteren werkt met behulp van classes op de items en ID’s op de buttons. Ook hebben we in deze les kennis gemaakt met LINT, maar we hebben afgesproken dat we dit later gaan downloaden en gezamenlijk checken. 
- Als feedback hebben we deze week gekregen om de mappenstructuur wat overzichtelijker te maken op GitHub. Hier gaan de back-enders mee aan de slag, maar zelf heb ik ook mijn onderdelen ook in mappen gestructureerd.

Les 1 week 5

Ik verder gegaan met de “create requests” pagina. Omdat wij deze met one primary action per screen gaan uitvoeren. Hier ga ik dus eerst per section mee aan de gang en daarna wil ik deze sections in een soort “slides” gaan plaatsen waardoor je dus door de vragen heen kunt gaan.

Les 2 week 5 
Ik heb als feedback gekregen dat het niet handig is om te filteren met classes en ID’s en ben er ook achter gekomen dat de data die ik nu in de html heb geschreven nog statisch is. Maar dat dat eigenlijk in een JSON file moet en met behulp van fetch() in de HTML moet worden geplaatst. Ook het filteren moet ik doen op basis van de data in het JSON bestand en niet met classes, want moet gebaseerd zijn met de styling. 


Les 3 week 5
Ik heb deze fouten als volgt opgepakt:
1. Ik ben eerst aan de slag gegaan met de data zelf te maken in een json file. (Foto JSON bestand)
2. Daarna wilde ik deze data fetchen in de html. Om dit goed te begrijpen heb ik deze(link) tutorial gekeken.
3. Toen het me gelukt was om de data van het JSON bestand netjes te fetchen, ben ik begonnen met het filter gedeelte. Ook dit heb ik onderzocht m.b.v deze video(link)
4. Ik gebruikte eerst classes op de requests cards, maar nu heb ik het html element data-name gebruikt (ook op de buttons). 
5. Daarna heb ik een categorie in het jSON bestand gemaakt, waarop ik wil gaan filteren.
6. Met java-script heb ik de juiste functions geschreven om de gefilterde items vervolgens te laten zien met de .hide class.

Les 4 week 5
Ik vond het in het begin minder leuk om weer helemaal opnieuw te moeten beginnen als het gaat om het filter aspect, maar ben blij dat het me is gelukt en dat ik nu ook mijn eigen JSON bestand heb kunnen gebruiken voor dit component. 


Les 1 week 6 
Nu ik de filters heb gefixt, ga ik aan de slag met de “create request pagina” hiervoor gebruik ik de dynamische HTML die Niels heeft geschreven. Met javascript zorg ik ervoor dat je makkelijk door het formulier heen kan scrollen. Ik wilde hiervoor eerst de libary van swiper [https://swiperjs.com/get-started#add-swiper-html-layout] gebruiken. Ik had me verdiept in de code en in de mogelijkheden op het gebied van de styling, maar kwam er achter dat ze toch niet hadden wat wij in Figma hadden ontworpen dus ben ik opzoek gegaan naar een ander alternatief. Dit was de code waar ik mee had geëxperimenteerd: Code voor swiper libary
<swiper-container init="false"> ... </swiper-container>
<script type="module">
  import { register } from 'swiper/element/bundle';

  register();

  const swiperEl = document.querySelector('swiper-container');

  const params = {
    // array with CSS styles
    injectStyles: [
      `
      :host(.red) .swiper-wrapper {
        background-color: red;
      }
      `,
    ],

    // array with CSS urls
    injectStylesUrls: ['path/to/one.css', 'path/to/two.css'],
  };

  Object.assign(swiperEl, params);

  swiperEl.initialize();
</script>


Les 2 week 6
Ik wilde een goede manier vinden om de vragen in een “slider” met buttons te maken en heb hiervoor naar meerdere tutorials op YouTube gekeken. Ik wilde namelijk dat de progressie balk er ook bij zou zitten en dat deze werkt. Ik heb hiervoor deze tutorial gebruikt: https://youtu.be/ySQB42xQnPU?si=dPdKigy38B9tZ_21. Dit ging eigenlijk prima. De tutorial ontbrak nog wel een paar functies zoals de progressie bar klikbaar maken. Met deze code: heb ik dat gefixt. 
progressSteps.forEach((step, idx) => {
    step.addEventListener('click', () => {
        formStepsNum = idx;
        updateFormSteps();
        updateProgressbar();
        console.log(formStepsNum)
    });
});


Les 3 week 6
Ik heb nu zo goed als de html css en javascript werkende voor de find requests page. Dus nu moet het nog gemerged worden met de back-end code van Niels. We hebben hierom dus ook onze eerste branch gepuilde en gepushed zodat we bij elkaars code konden. Niels heeft ook weer goede back-end code geschreven die ik nu ga vormgeven











