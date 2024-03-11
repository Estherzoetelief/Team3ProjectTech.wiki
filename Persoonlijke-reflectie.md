# Mike
# Mijn persoonlijke notities

## Vragen Feedbacksessie 1 Maart
 >_Hoe ver zouden we nu eigenlijk al moeten zijn?_
 >_Account aanmaken maar wat zou in ons concept nog meer backend zijn waar we aan kunnen werken?_

## Logboek
### Week 1
>Ik heb oefeningen gedaan met JS. Om het wat op te frissen. Ging eigenlijk vrij goed, het was weer even wennen, alles is gedaan en ben benieuwd wat we gaan kunnen maken._

### Week 2
>Ik heb kennis gemaakt met http request, response, nodeJS, NPM en de Data Api. Bij lange na niet alles onder de knie, wel vind ik het erg interessant en wil ik het graag leren, maar het is best overweldigend. Ik doe mijn best alles te volgen maar gaat vrij snel._

### Week 3
>Hier ben ik een formulier gaan maken. Heb even gekozen voor een simpel css styling. De gebruiker weet of hij/zij aan de eisen voldoet van het formulier zodra de achtergrond wat lichter wordt en een groene omlijning krijgt._

### Week 4
>Deze week heb ik de navigatie gemaakt, als component voor de hele website. Ik heb het responsive gebouwd zodat bij elk formaat de gebruiker een prettige gebruikerservaring heeft. Als team hebben we wireframes gemaakt en goed bedacht wat de stijl gaat worden en wie wat gaat aanpakken. Esther geholpen met toggle button en grid. Mijn doel is om notificaties te kunnen weergeven en een melding te laten tonen als er een melding binnenkomt._

# Niels

# Nicolas

# Lisa

# Procesverslag Lisa

## Inleiding
In deze wiki ga ik mijn persoonlijke vooruitgangen en proces bijhouden. 

## Week 1
In de eerste les hebben we uitgelegd gekregen hoe dit studie programma zal gaan verlopen en hebben we een inzicht gekregen op de opdracht waar we aan gaan werken. We mogen volgende week gaan kiezen tussen de specialisaties front-end en back-end. Ik denk dat ik voor front-end ga, omdat mijn skills wil verbeteren op het gebied van HTML/CSS/JavaScript, de fundamentele bouwstenen van front-end development. HTML definieert de structuur, CSS stelt de stijl in, en JavaScript voegt interactiviteit toe. Om hier een pro in te worden lijkt me erg leuk.

Als voorbereiding heb ik mij verdiept in de hoofdstukken 1 t/m 4 in de kennisbank en heb ik was basisprincipes van Javascript naar bovengehaald. Deze oefeningetjes waren prima te doen. Ik liep alleen vast bij de logische operatoren, maar na eventjes googelen en video's bekijken ben ik hier ook weer uitgekomen.


In les 2 zijn we begonnen met het kennismaken van git. Ik had hier nog nooit van gehoord en vond het in het begin moeilijk om het hele concept te begrijpen, maar ook hier heb ik mijzelf even een paar uurtje in verdiept en het is uiteindelijk gelukt om het te installeren en de termen te begrijpen. Ik heb daarvoor naar [deze video](https://youtu.be/RGOj5yH7evk?si=x1V-XoCCZJNuuggp) gekeken. Uit deze video heb ik de volgende notities gemaakt.


### Git & Github Notities

* Git is een free en open source version control system: The management of changes to documents.

**Terms**
* Directory - Folder
* Terminal - interface where you can put in text commands
* CLI - Text commands
* cd - Change directory / folder
* Repository - Project or the folder place where the project is kept
* Github - A website to host your repositories online, handig voor samenwerkingen of om je portfolio te laten zien

**Git Commands**
* clone - Bring a repository that is hosted somewhere like Github into a folder on your local machine
* add - Track your files and changes in Git
* commit - Save your changes in Git
* puch - Upload Git commits to a remote repo, like Github
* pull - Download changes from remote repo to your local machine, the opposite of push.

**Changes**
* Github: Changes are shown through colors: Red = deleted, green = added, white = stayed the same. 
* VSC: Changes are shown through colors: Red arrow = deleted, green = added, blue = small signs on the same line.

Bij de laatste les was ik helaas niet aanwezig, ondanks dat heb ik kunnen werken aan mijn JavaScript basis. Ik heb de overige hoofdstukken gelezen en de oefeningen gemaakt.

## Week 2

**Termen die ik heb geleerd:**

JSON = een handige manier om gegevens te organiseren en te delen, en het wordt veel gebruikt in softwareontwikkeling en webapplicaties. Je kunt verschillende soorten informatie opslaan in JSON, zoals tekst (strings), getallen, booleans, lijsten (arrays), en andere JSON-objecten

Node.js maakt het mogelijk om JavaScript-code buiten de webbrowser uit te voeren, zoals op een server. Hier zijn enkele belangrijke punten in eenvoudige taal:

NPM staat voor "Node Package Manager." Het is een tool waarmee ontwikkelaars JavaScript-pakketten kunnen ontdekken, delen en beheren. Hier is een uitleg in eenvoudige taal:

Command lines:
cd = change directory
cp = The cp command facilitates copying a file from one location to another or making a copy of the same file with a new name.

We hebben deze les veel theorie gekregen over API’s en deze heb ik nu ook toegevoegd aan mijn eigen repository.


### Fetch Notes

Dit gebruik je altijd om data op te halen uit een api, json bestand
Generieke functie om data aan een API te vragen, deze kan ik keer op keer herhalen.

Functie:
`async function getData(URL) {
	return (
		fetch(URL)
		.then ( response => response.json() )
		.then ( jsonData => jsonData )
	);
}`

In deze oefening heb ik de data opgeroepen en daarna de .then property gebruikt om de data in de html elementen te verwerken.

### Keuze Specialisatie

In deze week moesten ik de keuze maken of ik mij front- of back end wil verdiepen. Ik heb gekozen voor front-end, omdat ik nog beter wil worden in het coderen van de grafische vormgeving van een websites, denk aan animeren, responsive design, verschillende modus, filteren & sorteren etc. Op basis van deze keuze mochten we zelf de teams maken. 

**Team concept**
In de derde en laatste les hebben we gebrainstormd over het onderwerp van onze matching site. We hebben samen meerdere opties overwogen, maar waren er allemaal snel over uit dat het een website voor designers gaat worden. We hebben diezelfde les al wat schetjes gemaakt en in de vakantie ben ik aan de slag gegaan in figma. Hier heb ik een request pagina in ontworpen. We hadden afgesproken om het een beetje in de stijl van de app [cosmos](https://www.cosmos.so/home) te doen. 

<img width="1076" alt="Scherm­afbeelding 2024-03-01 om 12 23 52" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/e796c8bb-ace1-4465-b05b-fff5f74fd7ae">

## Week 3 
Deze week heb ik mij voornamelijk verdiept in het maken van formulieren en hier de data hiervan op te slaan in de data API. De uitleg op github begreep ik wel, maar toen ik eenmaal een formulier in html & css had gemaakt wist ik niet waar ik moest beginnen met de javascript. Hiervoor heb ik [deze video](https://www.youtube.com/watch?v=DqyJFV7QJqc) bekeken en hierdoor werd alles duidelijk. Het enige wat ik niet begreep was welke `URL` ik moest toevoegen aan het fetch element. 

<img width="361" alt="Scherm­afbeelding 2024-03-01 om 12 02 20" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/6f1d740a-4a3e-4258-be32-1af2f7203f90">

Uiteindelijk had ik het gevraagd aan een klas genoot en die had het even uitgelegd. En is het me gelukt om een POST request uit te voeren.


<img width="593" alt="Scherm­afbeelding 2024-03-01 om 12 09 24" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/150820060/133bfca4-82de-43cf-908d-3aa8a1be9bd9">


Daarna heb ik met de Tabbed Postman extensie gecheckt of de informatie daadwerkelijk in de API terecht kwam en dat deed het zoals je kunt zien op de bovenstaande afbeelding.


### Feedback vragen
Vanaf wanneer is het het verstandigst om onze code samen te voegen?


### Ontvangen feedback





# Esther

## Les 2
Tijdens deze les heb ik de formulier pagina aangemaakt. Hierbij heb ik het formulier gekoppeld aan de database. Ik heb het stappenplan in de github van de klas heel nauwkeurig gevolgd. Alles wat ik niet begreep heb ik opgezocht en meer over gelezen totdat ik heb begreep. Zo heb ik de hele code zelf geschreven en kan ik nu naast het uitleggen ook aanpassen. 

https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
https://www.altcademy.com/?ref=blog
https://developer.mozilla.org/en-US/docs/Web/API/fetch
## Les 3

#Week 4 

Deze week ben ik eerst begonnen met het oefenen van animaties. 
Daarna ben ik gaan brainstormen met mijn groepje
Daarna heb ik mijn wireframes gaan uitwerken. 

Naast de portfolio en landing pagina ben ik ook verantwoordelijk voor de toggle butten en de match knop.
<img width="622" alt="Scherm­afbeelding 2024-03-08 om 13 04 59" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144063625/7aed0ef7-b0b9-4824-bb33-9357c6b501f2">
<img width="549" alt="Scherm­afbeelding 2024-03-08 om 13 04 47" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144063625/1fcd0c40-19ea-4967-b645-d72aeac29ad9">
<img width="540" alt="Scherm­afbeelding 2024-03-08 om 13 04 43" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144063625/0bb6ac57-9b4a-4cbb-a340-8626d6b96d04">