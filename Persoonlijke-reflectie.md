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
<img width="200" alt="Scherm­afbeelding 2024-03-08 om 13 04 59" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144063625/7aed0ef7-b0b9-4824-bb33-9357c6b501f2">
<img width="200" alt="Scherm­afbeelding 2024-03-08 om 13 04 47" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144063625/1fcd0c40-19ea-4967-b645-d72aeac29ad9">
<img width="200" alt="Scherm­afbeelding 2024-03-08 om 13 04 43" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144063625/0bb6ac57-9b4a-4cbb-a340-8626d6b96d04">


### Week 6
> Deze week heb ik de jobs pagina gemaakt en ben ik begonnen met de match button. Ik heb geleerd van micheal hoe wanneer je position sticky, fixed en absolute gebruikt. Ook heb ik nog een paar tips gekregen van micheal: zoals bijvoorbeeld naast bij de css code ook bij de JS code goede benamingen kan opschrijven zodat je alles overzichtelijk houdt en makkelijk kan terugvinden. En hij heeft mij een tip gegeven om een extra animatie toe te voegen om het wat dynamischer over te laten komen. Ik heb in het begin van de week wel een fout gemaakt door samen met mike alle twee in de zelfde branch te gaan werken. Hierdoor was ik mijn werk kwijt geraakt. Gelukkig was ik die dag veel bezig met oefenen op code pen. Dit heeft ervoor gezorgd dat ik wat werk nog kon terug vinden en nog veel wist. 

> https://www.youtube.com/watch?v=YKPkDFs5DGY&list=PLVGpQnv1Jm4yxKcPhC0p2pv0k-eulDxhy
>https://codepen.io/Esther-Zoetelief/pen/qBwrqOB
>https://www.w3schools.com/howto/howto_js_popup_form.asp
>https://www.youtube.com/watch?v=ItyKJNyKQEU
 >https://www.youtube.com/watch?v=6-QoF1qY9Bw
https://www.w3schools.com/howto/tryit.asp?filename=tryhow_js_popup_form

functie uitleg voor de animation slide

Eerst heb ik gekozen voor een transform translate X methode.
Dvm width: 200vw en display flex zette ik de twee secties naast elkaar. 
Met een knop zorgde ik ervoor dat de JS code mbv transform translate x de secties heen en weer schoof. Ik had dit gedaan omdat je hierdoor een mooi bewegings effect kan creeëren. 

Omdat ik er later achter kwam dat de transform translate x invloed had op de rest van de code omdat het dus later wordt ingeschakeld en daardoor dus geen rekening meer houdt met de z-index. Moest ik gaan veranderen. Ik kon kiezen tussen de methode: left/right, dat werkt het zelfde als voorheen alleen dan dus left en right gebruiken. Of de scroll left. Ik heb voor het laatste gekozen omdat dit ervoor zorgt dat je naast de knop ook kan scrollen met je vinger. Dit zorgt voor een grotere toegankelijkheid. Omdat het goed responsive moet blijven. De "scroll.left" functie werkte snel en gemakkelijk. Om te zorgen dat hij ook weer terug ging scrollen heb ik in JS eerst verteld wat de standaard posisite is van de section. Daarna heb ik zodra je weer terug wou gezegd dat het weer terug moet naar die positie: 
divContainer.scrollLeft = origineleScrollPositie; // Terug naar de oorspronkelijke positie scrollen. 

Uiteindelijk werkt hierdoor dus weer de z-index endus de blur, de scroll en de knoppen. 

functie uitleg voor de matchknop 

const height = 100;
'${}' zorgt ervoor dat je functies makkelijk kan aanroepen, dit is de es6 methode. Dit  is makkelijker omdat je na de {} waar de functie instaat alles erachter kan typen wat dan gelijk wordt gezien js code. 
const style = `height: ${height}px;`;
console.log(style); // Output: height: 100px;


Landing page

Ik ben begonnen met het toevoegen van een loading page component. Dit heb ik gedaan met behulp 



Code pen:


Ik heb dit project voor het eerst gewerkt met code pen en heb daar veel van geleerd. Dit is een fijn programma omdat je er makkelijk lastige animaties over andere effecten kan uitproberen zonder dat het invloed heeft op de rest van de code. Ik vind het fijner dan andere programma's of een nieuw VSC bestand aan te maken omdat je hier makkelijk je werk kan terug zien en het automatisch op slaat. 

Ook heb ik een aantal filmpjes gekeken om mij beter te verdiepen met hoe het werkt en hoe je het kan gebruiken. 


***


# Page transistion:

***

## Wat doet de transistion nou precies?

Nadat ik de loading transistion heb gemaakt wou ik graag aan de slag met de page transistion. Eerst ben ik mij gaan verdiepen in hoe dat nou precies werkt. 

als je een page trainsistion wilt uitvoeren moet je verschillende dingen doen: 

* Zorg voor het laden en positioneren van de oude en nieuwe inhoud.
* Animeer de oude en nieuwe staten om de transitie te creëren.
* Voorkom dat onbedoelde gebruikersinteracties met de oude inhoud problemen veroorzaken.
* Verwijder de oude inhoud zodra de transitie is voltooid.

https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API

## Methode 1: Jquery: 

### theorie van Jquery

een Jquery is een bekende liberary die je kan gebruiken in JS. Het zorgt ervoor dat je makkelijk met de html kan samenwerken en de dom kan manipuleren. 

Zo kan je als je Jquery gebruikt: 
> $("roepenVanDeHtml")

gemakkelijk html oproepen. Je kan daarachter gelijk met een punt aangeven wat dat element moet doen zoals bijvoorbeeld: 
>  $(".loader").fadeIn() en $(".loader").fadeOut() 

hierbij geef je het element die je gelijk uit de html roept de functie fadeIN of fadeOut. 
Bij deze functie willen we inhoud in en uit laden. Dat kan je doen met behulp van AJAX. 
AJAX zorgt er dus echt expliciet voor om inhoud in een pagina in en uit te laden zonder dat de pagina refreshed. Dit is anders dan JSON die wisselt gegevens uit met bijvoorbeeld een api. 



Barba.js is een JavaScript-bibliotheek die wordt gebruikt voor het beheren van paginatransities in een single-page applicatie (SPA)-achtige omgeving.
Het maakt gebruik van AJAX-technologie onder de motorkap om inhoud van de server te laden en soepel tussen pagina's te navigeren zonder de volledige pagina te vernieuwen.
Barba.js biedt een gestructureerde manier om paginatransities te definiëren, inclusief overgangen, animaties en hooks voor het uitvoeren van aangepaste code tijdens verschillende fasen van de overgang.


AJAX is een techniek voor het asynchroon uitwisselen van gegevens tussen een webpagina en een server zonder de hele pagina te vernieuwen.
Het maakt gebruik van JavaScript om HTTP-verzoeken naar de server te sturen en de ontvangen gegevens te verwerken, waardoor dynamische en interactieve webpagina's mogelijk worden.





Ik ging verder op onderzoek uit en vroeg tijdens een interview of ik dit zelf kon doen. Deze persoon raadde mij het af omdat het heel erg ingewikkeld was. Je moet namelijk de content dynamisch en en uit laden vertelde hij. Toch was ik erg nieuwsgierig toe hoe ver ik kon komen en hoeveel ik kon leren. 

Ik ging veel artikelen lezen en kwam uiteindelijk uit op dit: 
> https://code.tutsplus.com/how-to-load-in-and-animate-content-with-jquery--net-26t

Hiervandaan heb ik mijn eigen code pen geschreven met behulp van de tutorial. Toch vond ik dat de overgang nog niet soepel genoeg was en vond ik de code niet helemaal correct geschreven hoe ik het zou schrijven. Ik wou dus verder gaan zoeken of ik een betere methode had. 
> https://codepen.io/Esther-Zoetelief/pen/GRLypBZ

Ik zocht wat tutorials en kwam bij deze uit. 

> https://www.youtube.com/watch?v=l2N8Xrsg2y4

In de video wordt een plugin barba gebruikt. De link heb ik opgezocht en kwam ik hieruit. 

> https://unpkg.com/browse/@barba/core@2.4.0/

Ik vond het lastig om te begrijpen wat ik hiermee moest doen. Ik heb wel vaker pluginss gebruikt maar weet nog niet altijd goed hoe ik het moet gebruiken. Daarom zocht ik op hoe je deze plugin moest gebruiken en kwam ik hieruit. 

> https://unpkg.com/pouchdb@3.2.1/docs/_site/getting-started.html

Deze link had een video erbij en liet zien hoe ik zon npm moest instaleren. Ik heb dit zorgvuldig bekeken en veel geleerd, vooral dat mensen dit 10 jaar geleden al begrepen. Maar helaas was ik nog niet heel veel verder gekomen wat ik met de barba moest doen. 

> https://www.youtube.com/watch?v=-Z7UF2TuSp0&t=3002s

Toen ging ik de readme lezen van de barba en kwam ik eral snel achter dat je een npm moest instaleren en een link in je script moest zetten. Ik heb in mijn terminal de npm geinstalleerd. 
Toen ben ik de code half gaan schrijven met mijn eigen code en een paar toegevoegde tabladen. Ik kwam er al snel achter dat je beter code pen kan gebruiken zodat geen andere code je werk beinvloed aangezien we 1 css pagina hebben voor alle tabladen. 

***


# Portfolio Work side 

***

### Flexbox

Ik heb verschillende manieren geprobeerd om mijn fotocollage te maken voordat ik uiteindelijk voor de gridmethode koos.

 Eerst dacht ik aan Flexbox, dit maakt flexibele lay-outs. Ik gaf elk element de display: flex; eigenschap,
Hierdoor werden mijn afbeeldingen buiten het scherm weergegeven als er niet genoeg ruimte was, wat resulteerde in een rommelige lay-out.

bij nader onderzoek ben ik erachter gekomen dat je met flex-wrap toe te voegen om ervoor te zorgt dat de elementen zich aanpasten aan verschillende schermformaten. Ik ben nu blij met de keuze die ik heb gemaakt, maar kan dit zeker gebruiken voor de volgende keer.




> section {
>   display: flex;
> }

> figure {
>   margin: 10px; /* Ruimte tussen de figuren */
> }



### Floats 
Vervolgens experimenteerde ik met floats, In veel artikelen stond dat dit een oudere techniek is maar nog steeds bruikbaar. Ik probeerde de figuren naast elkaar te laten drijven door de float: left; eigenschap toe te voegen, maar toen ik elke figuur een breedte van 50% gaf, overlapten ze elkaar deels en leken ze niet goed naast elkaar te passen. Het zorgde voor een rommelige en onduidelijke lay-out die niet aan mijn verwachtingen voldeed.



> figure {
>   float: left;
>   width: 50%; /* Elke figuur neemt 50% van de beschikbare breedte in beslag */
>   margin: 10px; /* Ruimte tussen de figuren */
> }

### Posistion absolute
Daarna overwoog ik absolute positionering, omdat je hiermee precies alles kan bepalen over de positie van elk element. Maar ik merkte al snel dat het beheren van de responsiviteit en het voorkomen van overlap een groot probleem was. Bovendien vereiste het veel extra werk om ervoor te zorgen dat de afbeeldingen goed werden weergegeven op verschillende schermformaten mbv mediaquery's , wat erg tijdrovend en complex was.



> section {
>   position: relative;
> }

> figure {
>   position: absolute;
>   top: 0;
>   left: 0;
> }

### Conclusie keuze display grid

Uiteindelijk besloot ik dat de gridmethode de meest geschikte optie was voor mijn fotocollage. Het biedt de perfecte balans tussen flexibiliteit en responsiviteit, waardoor ik mijn afbeeldingen gemakkelijk kon ordenen en de lay-out op een consistente manier kon beheren op verschillende apparaten. Met grid kan ik de grootte, positie en volgorde van mijn afbeeldingen nauwkeurig bepalen, waardoor ik een goeie collage kon maken. 



>  .work section:nth-of-type(2) {
>     display: grid;
>     grid-template-columns: repeat(9, 1fr);
>     grid-template-rows: repeat(20, 0.15fr);

> }

> .work section:nth-of-type(2) figure:nth-of-type(1) {
>     grid-area: 1 / 1 / 5 / 7;
>  
>     object-fit: cover;
> }

> .work section:nth-of-type(2) figure:nth-of-type(2) {
>     grid-area: 6 / 5 / 10 / 14;
>    
> }

> .work section:nth-of-type(2) figure:nth-of-type(3) {
>     grid-area: 8 / 1 / 12 / 4;
>    
> }

## Hover met tekst 
> https://bennettfeely.com/clippy/


***

#Scrol functie portfolio pagina

Ik heb voor scrollen gekozen omdat de transform translate x & y voor fouten zorgde in mijn code. Het was niet semantisch en beschadigde andere stukken van mijn code. Hierdoor werkte het scroll functie ook niet voor telefoon gebruik. 

***

## Scroll methodes

***

Eerst heb ik samen met micheal gekeken naar een goede oplossing. Hij stuurde deze link: 
https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollLeft

mijn code was toen dit geworden: 

**> let origineleScrollPositie = 0;**

> const workClick = () => {
>     button.style.left = '0';
>     // divContainer.classList.remove('moveJobs');
> //   document.getElementById(".animationSlide").scrollLeft += 90;
> //   divContainer.scrollleft -= 1200;
> // document.querySelector("animationSlide") = divContainer;
> //   console.log("hallo");
**> button.style.left = '0';**
**> divContainer.behavior = "smooth";**
**> divContainer.scrollLeft = origineleScrollPositie; // Terug naar de oorspronkelijke positie scrollen**
> console.log("Hallo");
>     // elementJobs.classList.add('hidden');
> };

> const jobsClick = () => {
> //     button.style.left = '5em';
> //     // divContainer.classList.add('moveJobs');
> //     // console.log("tesdjsklfjasdklfa;jsjt")
> // //  divContainer.scrollright = ;
> // divContainer.scrollLeft += 1400;
> // // .animationSlide = divContainer;
> //   console.log("doei");
> button.style.left = '5em';
**> origineleScrollPositie = divContainer.scrollLeft;**
**> // divContainer.behavior = "smooth"; **
**> // Opslaan van de oorspronkelijke scrollpositie**
**> divContainer.scrollLeft +=  elementWork.offsetWidth; // Scrollen naar rechts**
> console.log(elementWork.offsetWidth);

>     // elementJobs.classList.remove('hidden');
> };

buttonJobs.addEventListener("click", jobsClick);
buttonWork.addEventListener("click", workClick);


De behaviour smooth methode werkte niet. Dat wou ik graag oplossen dus ik ging meer onderzoeken. Uiteindelijk had ik onderzocht dat je naast de scroll left ook andere manieren had om te zorgen dat het van links naar rechts gaat. 

verschillende functies: 

scrollIntoView(): Deze functie gebruik je  wanneer je een element volledig op je scherm wilt laten verschijnen. Het  zorgt ervoor dat het element zichtbaar wordt. Een nadeel is dat  het soms lastig zijn omdat je niet exact kunt voorspellen waar op het scherm het element zal verschijnen. Deze manier is net zoals display flex waarmee je iets kan positioneren naar verschillende kanten. Je kan hier ook true en false voor gebruiken om het dus heen en weer te laten gaan. 

> const element = document.getElementById("box");

> element.scrollIntoView();
> element.scrollIntoView(false);
> element.scrollIntoView({ block: "end" });
> element.scrollIntoView({ behavior: "smooth", block: "end", inline: "nearest" });

> https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView

Ik heb op codepen opgezocht hoe andere dit gebruikte: 

> https://codepen.io/jonkab/pen/zYXYBXW
> https://codepen.io/Esther-Zoetelief/pen/ZEZrYBq
> https://codepen.io/gregrickaby/pen/abqRMvR


scrollTo(): Met deze methode kun je nauwkeurig scrollen naar een specifieke positie, zowel horizontaal als verticaal. Het is handig als je echt specifiek wilt zijn over waar je naartoe wilt scrollen. Het het kost meer werk dan scrollIntoView(), maar het geeft wel meer controle. Ik denk dat dit een soort position absolute is waarmee je gewoon met pixels of andere maten het precies afmeet. 

> scroll(x-coord, y-coord)
> scroll(options)

> https://developer.mozilla.org/en-US/docs/Web/API/Window/scroll

scrollLeft: Als je alleen horizontaal wilt scrollen, is dit de methode die je moet gebruiken. Het is zeer specifiek voor horizontaal scrollen. Het enige nadeel is dat het alleen werkt voor horizontaal scrollen en niet voor verticaal scrollen.
> https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollLeft










## transform translate

## left & right 


