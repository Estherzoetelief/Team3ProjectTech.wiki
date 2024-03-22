# Naam 
## Mijn persoonlijke notities
> hier informatie 

## Vragen Feedbacksessie 
>  hier informatie 

## Logboek
### Week 1
>info

### Week 2
>info

### Week 3
>info

### Week 4
>info

### Week 5
>info





# Mike
## Mijn persoonlijke notities

## Vragen Feedbacksessie 
1 Maart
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

### Week 5
Ik ben bezig geweest met code om afbeeldingen op te slaan in de webserver. Want dat is het meest voor de hand liggend/logisch. Eerst had ik code gemaakt om afbeeldingen te posten naar de database, maar dat is natuurlijk niet de bedoeling.

> // Deze gaan we niet gebruiken want we willen afbeeldingen op schijf opslaan, webserver.
AFBEELDINGEN TOEVOEGEN AAN DE DATABASE
const photosCollection = db.collection('photos');

> app.post('/api/portfolio/photos', (req, res) => {
    const { userId, photoData } = req.body;

> Opslaan van de foto in de database
photosCollection.insertOne({ userId, photoData }, (err, result) => {
 if (err) return res.status(500).send(err);
   res.status(201).send('Photo added to portfolio successfully');
   });
 });



ik dacht voor de toekomst misschien de afbeeldingen kunnen verwijderen, dus ik het een stukje theorie geschreven zodat we de fs functie eventueel kunnen gebruiken, op een later stadium.

> fs kan gebruikt worden in combinatie met Multer om de configuratie voor het 
 opslaan van afbeeldingen op de server aan te passen. Het kan handig zijn 
 als je verdere functionaliteit nodig hebt voor het werken met bestanden 
 op de server. Bijvoorbeeld, als we na het uploaden van een afbeelding 
 met Multer verdere verwerking nodig hebben, zoals het verplaatsen of 
 verwijderen van bestanden, dan kan fs daarbij van pas komen.


>  Code voor opslaan fotos in webserver.
 const multer = require('multer')
 const storage = multer.diskStorage({
    destination: function (req, file, cb) {
      cb(null, './uploads')
    },
    filename: function (req, file, cb) {
      cb(null, file.originalname)
    }
})
const upload = multer({ storage: storage })


app.use('/a',express.static('/b'));
Above line would serve all files/folders inside of the 'b' directory
And make them accessible through http://localhost:3000/a.

app.use(express.static(__dirname + '/public'));
app.use('/uploads', express.static('uploads'));

app.post('/profile-upload-single', upload.single('profile-file'), function (req, res, next) {
  // req.file is the `profile-file` file
  // req.body will hold the text fields, if there were any
  console.log(JSON.stringify(req.file))
  var response = '<a href="/">Home</a><br>'
  response += "Files uploaded successfully.<br>"
  response += `<img src="${req.file.path}" /><br>`
  return res.send(response)
})

app.post('/profile-upload-multiple', upload.array('profile-files', 12), function (req, res, next) {
    // req.files is array of `profile-files` files
    // req.body will contain the text fields, if there were any
    var response = '<a href="/">Home</a><br>'
    response += "Files uploaded successfully.<br>"
    for(var i=0;i<req.files.length;i++){
        response += `<img src="${req.files[i].path}" /><br>`
    }
    
    return res.send(response)
})
   

 app.listen(port,() => console.log(`Server running on port ${port}!`))_

Hier schrijf ik nu het deel van de images van esther haar portfolio pagina vervangen of toevoegen met de images die geupload zijn in mijn deel.

>const path = require('path');
const fs = require('fs');

app.use(express.static('public'));

app.get('/images', (req, res) => {
    const imageDir = path.join(__dirname, 'uploads');
    fs.readdir(imageDir, (err, files) => {
        if (err) {
            console.error('Error reading directory:', err);
            res.status(500).send('Error reading directory');
            return;
        }

        const images = files.filter(file => file.endsWith('.png') || file.endsWith('.jpg'));
        res.json(images);
    });
});

app.listen(port, () => {
    console.log(`Server listening at http://localhost:${port}`);
});


# Niels

#### Product
> Wat heb je onderzocht? Waarmee heb je geëxperimenteerd?

Deze week stond in het thema van formulieren. Tijdens les 3.1 leerde we de basis en hoe we met simpele HTML & CSS al een gebruiksvriendelijke formulieren kunnen opzetten. Bij de lesopdracht analyseerde we een uitgebreid code-voorbeeld en kregen we uiteindelijk de opdracht om het formulier te koppelen aan de Data API van ons groepje. Als huiswerkopdracht voor de volgende les moesten we een formulier coderen voor het aanmaken van een account.
# 
       <form action="/account-aanmaken" method="POST">
        <h2>Registreren</h2>
        <p>Vul je gegevens in</p>

        <label for="naam">Gebruikersnaam</label>
        <input id='naam' type="text" name="naam">

        <label for="wachtwoord">* Wachtwoord</label>
        <label for="wachtwoord">Min. 6 letters + 1 cijfer/symbool</label>
        <input type="password" name="wachtwoord" id="wachtwoord" pattern="^(?=.*\d)(?=.*[!@$-_])[A-Za-z\d!@$-_]{6,12}$" title="Minimaal 6-12 tekens, 1 cijfer en 1 symbool vereist" required>
       
        <label for="geboortedatum">Geboortedatum</label>
        <input type="date" name="geboortedatum" id="geboortedatum">

        <input type="submit" value="Account aanmaken">
       </form>

<img width="1512" alt="Screenshot 2024-03-01 at 10 04 29" src="https://github.com/nielsbakker04/project-tech/assets/144062046/898d659e-97a8-41a5-a60e-cadc5d03ae64">

Wat heb ik geleerd?
* Label toevoegen voor goede semantische code
* Geëxperimenteerd met verschillende input types
* Verdiept in patterns & regular expressions

Vervolgens heb ik het formulier uitgebreid met een bevestiging van het registreren. In deze bevestiging waren de ingevulde gegevens verwerkt door middel van de volgende code:

`//	res.send(Bedankt voor het registreren onder de naam: ${req.body.naam}, wachtwoord: ${req.body.wachtwoord} en geboortedatum: ${req.body.geboortedatum})`

Later heb ik hiervoor een aparte ejs view-pagina voor aangemaakt. Met <%=> annotatie heb ik dynamische code toegevoegd waardoor de ingevulde gegevens in de html worden verwerkt. Hieronder zie je de code en resultaat.

<img width="1148" alt="Screenshot 2024-03-01 at 10 03 26" src="https://github.com/nielsbakker04/project-tech/assets/144062046/22537b78-1780-48e0-b75f-7ae3fd2064d3">

<img width="1512" alt="Screenshot 2024-03-01 at 10 04 52" src="https://github.com/nielsbakker04/project-tech/assets/144062046/26162bb5-6165-4ff6-be79-30845576b0d6">


#### Proces
> Welke keuzes heb je gemaakt en waarom?

***

## Feedbackvragen
> Vragen aan je teamleden en/of docent over jouw werk en/of functioneren

* Ik heb nu de css telkens in de html geschreven. Waar moet dit officieel staan? Is dit static CSS?


***

## Hulpvragen
> Welke aspecten van je taken/verantwoordelijkheden heb je hulp bij nodig?

* Het toevoegen van de gebruikersgegevens aan een database (front-enders)
* Inlog pagina die kijkt over naam overeenkomt met het wachtwoord in de database


## Opbrengst van de feedback

* niet te veel nadruk om semantisch (wel mee beginnen daarna classes prima)
*
*

<img width="660" alt="Screenshot 2024-03-10 at 13 09 11" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/8df787e9-148d-4412-b4d2-ea4d1475e2ad">


# Week 4

## Verslag

#### Product
> Wat heb je onderzocht? Waarmee heb je geëxperimenteerd?

Les 4.1 begon met een kleine opfrissing over de theorie van voorgaande lessen maar daarna volgde een uitgebreide uitleg over MongoDB databases. Er is besproken waar ze voor gebruikt kunnen worden, hoe je ze aanmaakt & koppelt aan je code en wat je er vervolgens mee kunt doen. Bijpassende termen die ik heb geleerd zijn find, findOne, insertOne, update of delete. 

Vervolgens had ik samen met Mike, de andere back-ender van onze groep, een database aangemaakt via MongoDB. Onze gegevens hebben we in een .env geschreven en natuurlijk! vermeld in de .gitignore (was eerste keer fout gegaan :)). Om connectie te maken met deze database gebruikte we de code snippet die al voor ons op GitHub stond. Zie hieronder.

<img width="1068" alt="Screenshot 2024-03-10 at 13 25 51" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/ddb59502-c490-48fb-8a86-882b51d27723">

Deze week hebben we ook als groepje ook ons concept en de flow aangescherpt. Zo waren we in staat om de verschillende componenten van de website te identificeren en te verdelen per persoon. Uit het overleg is gekomen dat ik het Sign-in / sign-up component ga verzorgen. Dit is een typisch back-end onderdeel, waarbij ik informatie naar de database kan sturen en ophalen. Ik was gelijk begonnen met het ontwerpen van de twee schermen in onze huisstijl. 

![Sign Up](https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/fbda3e31-47ac-45a5-a6f8-2421d2156009)
![Sign In](https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/61b22bf1-f32f-4e07-9a5e-cc3e3fe7a49e)
Ik heb deze schermontwerpen omgezet naar HTML & CSS. 

Op de registreren-pagina kan een gebruiker gegevens invullen om een account aan te maken. Dit formulier heb ik gekoppeld aan de database. De gebruikers verschijnen in de database met de gegevens die ze hebben opgegeven. Dat gebeurt via deze code in javascript:

`async function addUser(req, res){
    result = await collection.insertOne({
        name: req.body.name,
        username: req.body.username,
        email: req.body.email,
        password: req.body.password
    })`

In de MongoDB-database ziet dat er zo uit:

<img width="958" alt="Screenshot 2024-03-17 at 16 31 27" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/d79bd8b1-fde2-44f6-82c6-d13cfafee40f">

Vervolgens was het natuurlijk een logische stap om ervoor te zorgen dat het inlog formulier daadwerkelijk kijkt of het mailadres en het wachtwoord overeenkomen. Dat heb ik gerealiseerd door verbinding te maken met de database, te zoeken naar het ingevulde mailadres en kijken of het ingevulde wachtwoord gelijk is aan het wachtwoord dat bij dit mailadres hoort. Dat gebeurt via deze code:

<img width="939" alt="Screenshot 2024-03-17 at 16 36 15" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/c4d5e62a-92a0-4a0a-a89c-8b8aad8ebe26">



## Week 6

De functionaliteit van de inlog en registreren formulier was compleet, dus ik ging op zoek naar een nieuwe component. Aangezien we een project-aanmaken en een project-showcase pagina hadden in ons concept leuk het me leuk om dit te realiseren zodat je projecten kunt aanmaken die daadwerkelijk in op de showcase pagina verschijnen. 

1. Nieuw formulier aangemaakt voor het creëren van een project.
2. Multer geïnstalleerd voor het uploaden van een foto.
3. Een nieuwe collectie aangemaakt in de mongodb database. Vervolgens het formulier gekoppeld aan de database:
<img width="647" alt="Screenshot 2024-03-21 at 23 14 37" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/e0cba52a-d3a4-4ae6-9fb1-85a112f21973">

Via het formulier verschenen er nu objecten in de database, maar nu wilde ik deze ook op een andere html pagina tonen. 

`async function showRequests(req,res) {
  
const requestList = await collection2.find({}).toArray()
res.render('requests.ejs', {requests: requestList})
}`

Het was fijn dat Liza al de frontend voor de pagina had gedaan. Hierdoor hoefde ik geen aandacht te besteden aan het styling maar kon ik mij focussen op het dynamisch generen van projecten. Door de functie hierboven wordt de db omgezet naar een array. Vervolgens heb ik mbv een forEach formule en stukjes ejs dynamische code geschreven die wordt ingevuld met de gegevens uit de database:

<img width="851" alt="Screenshot 2024-03-21 at 23 27 34" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/d8d943be-2944-42e2-b729-c2ad1ecb76a4">

# Nicholas 
## Mijn persoonlijke notities
> 

## Vragen Feedbacksessie 
> hier informatie 

## Logboek
### Week 1
> De eerste week was ik vooral herhaaloefeningen aan het doen om weer een beetje in te komen als frontender.

### Week 2
> In de tweede week maakten we groepjes en was ik met mijn groepje bezig met brainstormen over een unieke matchingsapplicatie. Uiteindelijk kwamen we op een goed idee: een matchingsapplicatie voor designers. Iedereen kreeg een pagina of functionaliteit toegewezen. We maakten een gezamenlijke Figma-bestand aan en begonnen daar onze pagina's te designen en zo ontstond er een stijlguide.

### Week 3
> Deze week heb ik een structurele basis neergezet voor de discoverpagina. Verder ben ik gaan onderzoeken welke micro-interacties/animaties ik wil gaan implementeren. Voor de detailpagina wil ik een 3D tilt mouse effect gebruiken op de afbeelding en heb hier alvast een werkend prototype van gemaakt. Echter liep ik wel tegen een probleem aan: het lukte mij niet om deze afbeelding 'sticky' te maken, terwijl dit mij vrij makkelijk leek. Ook heb ik geëxperimenteerd met een mouse tracking effect op de discoverpagina. Dit werkte enigszins wel alleen paste niet helemaal bij de gebruiksdoeleinden, dus ik heb dit achter wegen gelaten. De stappen hierna zijn verder onderzoeken welke micro-interacties/animaties ik nog ga implementeren, de pagina's stijlen en het koppelen aan de data API's.

### Week 4
> Deze week heb ik onze applicatie gekoppeld aan de Unsplash API. Op de discoverpagina worden nu elke keer 30 willekeurige afbeeldingen dynamisch ingeladen. Verder heb ik de navbar gemaakt. Ik heb hierbij een mouse tracking effect gemaakt met 'sparkles'.

### Week 5
> Deze week heb ik er voor gezorgd dat de geklikte afbeelding op de discoverpagina te zien is op de detailpagina. Daarna heb ik de rest van de detailpagina gestijld. Bij het stijlen maakte ik verzonnen tags die de afbeelding zou kunnen hebben. Ik vroeg me toen af of deze tags kunnen corresponderen met de afbeelding. Hetzelfde geld voor de titel. Dit ga ik later nog verder onderzoeken, want dat is een interessante toevoeging alleen heeft niet super veel prioriteit.

### Week 6
> Deze week ben ik vooral bezig geweest met het herschrijven en samenvoegen van mijn code. Mijn CSS was namelijk verdeeld over twee bestanden, dus deze heb ik samengevoegd. Ook gebruikte ik nog te veel div's, terwijl dit sections moesten zijn. Verder was mijn Javascript in ES5 geschreven, dus dit heb ik omgezet naar ES6.

> Daarnaast ben ik bezig geweest met de like-functie. Wanneer je nu over een afbeelding hovert van de discoverpagina, verschijnt er in die afbeelding rechtsboven een like-button. Wanneer je hier op klikt, laat de like-icon in de navbar een kleine animatie zien. Ik wil hier nog aan toevoegen dat wanneer je op like-button klikt dat deze veranderd, zodat je kan zien dat deze afbeelding is geliket.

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

## Mijn persoonlijke notities
> hier informatie 

## Vragen Feedbacksessie 
>  hier informatie 

## Logboek
### Week 1


> Tijdens deze les heb ik de formulier pagina aangemaakt. Hierbij heb ik het formulier gekoppeld aan de database. Ik heb het stappenplan in de github van de klas heel nauwkeurig gevolgd. Alles wat ik niet begreep heb ik opgezocht en meer over gelezen totdat ik heb begreep. Zo heb ik de hele code zelf geschreven en kan ik nu naast het uitleggen ook aanpassen. 

https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
https://www.altcademy.com/?ref=blog
https://developer.mozilla.org/en-US/docs/Web/API/fetch


### Week 4 
> Deze week ben ik eerst begonnen met het oefenen van animaties. 
Daarna ben ik gaan brainstormen met mijn groepje
Daarna heb ik mijn wireframes gaan uitwerken. 

> Naast de portfolio en landing pagina ben ik ook verantwoordelijk voor de toggle butten en de match knop.
<img width="622" alt="Scherm­afbeelding 2024-03-08 om 13 04 59" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144063625/7aed0ef7-b0b9-4824-bb33-9357c6b501f2">
<img width="549" alt="Scherm­afbeelding 2024-03-08 om 13 04 47" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144063625/1fcd0c40-19ea-4967-b645-d72aeac29ad9">
<img width="540" alt="Scherm­afbeelding 2024-03-08 om 13 04 43" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144063625/0bb6ac57-9b4a-4cbb-a340-8626d6b96d04">


### Week 6
> Deze week heb ik de jobs pagina gemaakt en ben ik begonnen met de match button. Ik heb geleerd van micheal hoe wanneer je position sticky, fixed en absolute gebruikt. Ook heb ik nog een paar tips gekregen van micheal: zoals bijvoorbeeld naast bij de css code ook bij de JS code goede benamingen kan opschrijven zodat je alles overzichtelijk houdt en makkelijk kan terugvinden. En hij heeft mij een tip gegeven om een extra animatie toe te voegen om het wat dynamischer over te laten komen. Ik heb in het begin van de week wel een fout gemaakt door samen met mike alle twee in de zelfde branch te gaan werken. Hierdoor was ik mijn werk kwijt geraakt. Gelukkig was ik die dag veel bezig met oefenen op code pen. Dit heeft ervoor gezorgd dat ik wat werk nog kon terug vinden en nog veel wist. 

> https://www.youtube.com/watch?v=YKPkDFs5DGY&list=PLVGpQnv1Jm4yxKcPhC0p2pv0k-eulDxhy
>https://codepen.io/Esther-Zoetelief/pen/qBwrqOB
>https://www.w3schools.com/howto/howto_js_popup_form.asp
>https://www.youtube.com/watch?v=ItyKJNyKQEU
 >https://www.youtube.com/watch?v=6-QoF1qY9Bw
https://www.w3schools.com/howto/tryit.asp?filename=tryhow_js_popup_form