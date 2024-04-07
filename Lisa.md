Huiswerk voor vrijdag:
Les 1.3 javascript lezen & opdrachten maken
Git onder de die krijgen & GitHub ook

Git & GitHub
Git is een free en open source version control system: The management of changes to documents.

Terms
Directory - Folder
Terminal - interface where you can put in text commands
CLI - Text commands
cd - Change directory / folder
Repository - Project or the folder place where the project is kept
Github - A website to host your repositories online, handig voor samenwerkingen of om je portfolio te laten zien

Git Commands 
clone - Bring a repository that is hosted somewhere like Github into a folder on your local machine
add - Track your files and changes in Git
commit - Save your changes in Git
puch - Upload Git commits to a remote repo, like Github
pull - Download changes from remote repo to your local machine, the opposite of push.

- Github: Changes are shown through colors: Red = deleted, green = added, white = stayed the same. 
- VSC: Changes are shown through colors: Red arrow = deleted, green = added, blue = small signs on the same line.

Github workflow


Les 1 week 2

JSON = een handige manier om gegevens te organiseren en te delen, en het wordt veel gebruikt in softwareontwikkeling en webapplicaties. Je kunt verschillende soorten informatie opslaan in JSON, zoals tekst (strings), getallen, booleans, lijsten (arrays), en andere JSON-objecten

Node.js maakt het mogelijk om JavaScript-code buiten de webbrowser uit te voeren, zoals op een server. Hier zijn enkele belangrijke punten in eenvoudige taal:

NPM staat voor "Node Package Manager." Het is een tool waarmee ontwikkelaars JavaScript-pakketten kunnen ontdekken, delen en beheren. Hier is een uitleg in eenvoudige taal:


Command lines:
cd = change directory
cp = The cp command facilitates copying a file from one location to another or making a copy of the same file with a new name.

We hebben deze les veel theorie gekregen over API’s (maak morgen verder af)


Les 2 week 2

Dit gebruik je altijd om data op te halen uit een api, json bestand
Generieke functie om data aan een API te vragen, deze kan ik keer op keer herhalen.

Functie:
async function getData(URL) {
	return (
		fetch(URL)
		.then ( response => response.json() )
		.then ( jsonData => jsonData )
	);
}


In deze oefening heb ik de data opgeroepen en daarna de .then property gebruikt om de data in de html elementen te verwerken.

<img width="684" alt="Scherm­afbeelding 2024-02-15 om 11 50 30" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/34fbf58b-5dfd-4c1d-9097-ae2f60e453fb">


Les 3 week 2
JavaScript library =  Code that already exists for us developers to use this could be: 
- General purpose
- Animation
- Form enhancement
- Video
- Many more…


Les 4 week 2 
- Concept is bedacht en team ook


Vakantie huiswerk
- Request pagina maken in Figma
- Misschien al een beetje coderen
- Javascript oefenen!!!
- Nieuw portfolio maken


Les 1 & 2 week 3
- Formulieren leren 
- Animeren even opfrissen
- Request pagina gemaakt

Donderdag 
Formulieren oefenen - tutorials bekijken en meedoen
Animaties oefenen - tutorials meedoen

Les 1 week 4
Libaries importeren doe je via de <script> tag ONDERAAN het html bestand.

Drag & drop library: 
<script src="https://cdn.jsdelivr.net/npm/sortablejs@latest/Sortable.min.js"></script>

Hier selecteer je de hele lijst en NIET een losse list-element!


Wanneer je de “ghost” of andere dingen wilt aanpassen, moet je de klas toevoegen aan de css en deze ook in het javascript object zetten:

Op GitHub staan deze gegevens: https://github.com/SortableJS/Sortable
<img width="356" alt="Scherm­afbeelding 2024-03-04 om 10 36 40" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/d204940e-a898-47ad-9d0c-92cf33ad02bc">

Javascript:
<img width="356" alt="Scherm­afbeelding 2024-03-04 om 11 00 42" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/47d3e76b-d16f-4452-911a-fec4beeb36fd">

Css:
<img width="356" alt="Scherm­afbeelding 2024-03-04 om 11 02 14" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/6e18b414-b2af-405e-bdde-4b098c5d20ee">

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

Object naam: Requestcard
Array:
Titel
Text
Max. Amount
Date
Person




Notities 
- 1 & 2  samenvoegen
- Influencers 


Zoek op voor animaties:
Smooth Background Color Change on Scroll in Elementor


Vormgeving is af, nu nog even code netjes maken met comments en juiste selectors. ✅✅


Feedback ontvangen en dat aanpassen check ✅✅

Landing page 
- Smooth Background Color Change on Scroll 
- Parallex effect 
- Mouse hover cool effects
- Informatie scroll effects
- Video tutorial volgen van codegrid op yt
- GSAP begrijpen



Inhoud Landing page:
How does it work?

For who, by who?

FAQ

Get inspired by Spark ( laat hier wat werk zien van spark)

Explore popular categories of Spark (kaartjes): kunnen filteren

