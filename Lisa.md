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
