
## A. Oriënteren en begrijpen
> (1) Kiest en verantwoordt passende technische oplossingen bij het ontwerp probleem

<img width="912" alt="Screenshot 2024-04-09 at 10 58 09" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/89033658-e2d3-4e70-8f7a-44561c65bbe3">

### Notities lesaanbod 

#### Multer

Een belangrijke functionaliteit bij het aanmaken van een project op onze website is het toevoegen van afbeeldingen. Tijdens de les hebben we kennis gemaakt met Multer, een middleware waarmee we afbeeldingen vanuit een form kunnen uploaden. Echter was Ivo een beetje sceptisch over het gebruik van Multer, aangezien het niet helemaal secure zou zijn. Hier heb ik wat research naar gedaan en heb ook andere opties verkent. Hieronder zie je een foto die ik tegenkwam en o.a op basis hiervan blijkt dat Multer toch de beste optie blijkt.

<img width="420" alt="Screenshot 2024-03-26 at 20 26 33" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/72422757-e165-471a-b152-7dd8796270f8">

Multer heb ik gebruikt bij het kiezen van een profielfoto en bij het aanmaken van een nieuw project. 

Bij de profielfoto ging dat vrij eenvoudig via deze twee regels code. 
`profile_picture: req.file.filename`
`<input type="file" name="profilePicture" id="profile-picture" required>`
###
Bij het aanmaken van het project ging het om meerdere foto's en dat ging op een iets andere manier:
`<input type="file" name="images" accept="image/*" required multiple>`
`.post('/send-request', upload2.array('images', 6) ,addRequest)`
`const images = req.files.map(file => file.filename);`

Het resultaat ziet er zo uit in de MongoDB database:
<img width="955" alt="Screenshot 2024-04-07 at 20 49 17" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/4ce52317-dfac-4f74-92fb-29c667fb640d">





***

#### Performance 

* Laadt snel
* Komt hoger in Google search ranking 
* Bespaart energie en daardoor CO2 uitstoot

Optimaliseer afbeeldingen door ze met de goede afmetingen op te slaan. 
Minify frontend code zoals CSS / Javscript om de bestandsgrootte te verkleinen. 
Lazy loading: resources pas inladen wanneer ze nodig zijn. 

##### Build tooling

* Je code linten
* Je plaatjes optimaliseren
* Je JS en CSS minify-en
* Al je losse styling info samenvoegen tot één CSS

***

#### ESLint

Een linter helpt bij het schrijven van nette, leesbare code en verbetert de samenwerking binnen ons team. Om efficiënt gebruik te maken van een linter hebben we als team code standards opgesteld voor dit project. Voor het gebruik van ESLint hebben we bepaalde afspraken gedefineerd:
 
> ? How would you like to use ESLint? …
* To check syntax, find problems, and enforce code style
###
> ? What type of modules does your project use? … 
 * JavaScript modules (import/export)     --> voor de Front-enders
 * CommonJS (require/exports).            --> voor de Back-enders
###
> ? Which framework does your project use? … 
* None of these 
> ? Does your project use TypeScript? › No
> ? Where does your code run? … 
* ✔ Browser --> voor de Front-enders
* ✔ Node  --> voor de Back-enders
> ? How would you like to define a style for your project? … 
* Answer questions about your style
> ? What format do you want your config file to be in? … 
* JSON
> ? What style of indentation do you use? … 
* Spaces
> ? What quotes do you use for strings? … 
* ❯ Double
> ? What line endings do you use? … 
*  Unix   ---> voor Mac-gebruikers
*  Windows
> ? Do you require semicolons? › No

Vervolgens heeft Mike in de laatste week van het project ESLint door onze code heen gehaald om te kijken of er (volgens deze opgestelde code standars) verbeteringen in onze code zat. Dat bleken er heel veel te zijn, zoals je hieronder op de foto kunt zien. Mike heeft met behulp van de autofix functie veel veel van deze fouten opgelost maar er waren ook verbeteringen waardoor de functionaliteit van de website ten koste ging. Uiteindelijk is onze code dus niet geheel (ESLint-)error vrij maar zijn we wel bekend geworden met de werking ervan.

![Screenshot 2024-04-09 at 11 21 09](https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/d1e46543-575d-4a3e-a916-2c3fc050e19c)


***

#### Sessions

Tijdens de les was de uitleg over session vrij summier, waarbij het niet ver verder ging dan het installeren en koppelen van de express-session module. Daarom heb mezelf verder verdiept in dit onderwerp, bijvoorbeeld door middel van deze bronnen: 

1.  https://www.youtube.com/watch?v=oExWh86IgHA
2.  https://www.npmjs.com/package/express-session

Vervolgens heb ik deze theorie toegepast in mijn eigen code. Ik heb sessions aangemaakt bij het inloggen en registreren, met daarin gegevens van de gebruiker zoals de username of profile picture. 

<img width="930" alt="Screenshot 2024-04-03 at 22 06 04" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/fa9f58c4-e6f6-4e9d-9fd6-11259f4e4580">

Op deze manier kon ik altijd terug refereren naar deze gegevens en dat kwam bij veel componenten van pas, zoals de navbar. Zodra iemand inlogt / registreert verschijnt daar nu hun gekozen username en profielfoto. 

<img width="1512" alt="Screenshot 2024-03-28 at 11 34 08" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/698a0339-67ec-4f2a-9d27-ee0f18f29455">


***

#### Git Large File Storage

In week 7 liep ik tegen een probleem aan tijdens het committen naar onze git repo.

`remote: error: File static/upload/264be72bffc540b0f78093f615dd78ec is 125.08 MB; this exceeds GitHub's file size limit of 100.00 MB         remote: error: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.`

Door deze te grote bestanden kon ik mijn werk niet naar GitHub uploaden, wat toch wel een probleem was aangezien ik de meest up to date versie had van onze website. Om te zorgen dat ons groepje deze versie kon gebruiken ben ik op zoek gegaan naar oplossingen. Ik heb mij verdiept in in Git LFS door de documentation te lezen en veel tutorials te kijken.


<img width="983" alt="Screenshot 2024-03-24 at 21 11 59" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/9653e859-f2d9-4d89-8810-774d1127a3fa">







## B. Verbeelden en conceptualiseren
> (1) Vertaalt het belang van eindgebruikers naar ideeën en concepten 

<img width="908" alt="Screenshot 2024-04-09 at 10 59 53" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/3493e138-8ce8-4e17-a664-4384cf6763f3">

### Brainstorm sessie

* Vakantie land / maatje vinden
* Recept zoeken op basis van voorkeuren en ingrediënten
* Passende film voor jou en je vrienden

***

### Uiteindelijk concept

Bent u een gepassioneerde ontwerper die op zoek is naar nieuwe mogelijkheden om uw talent te laten zien en uw portfolio uit te breiden? Stel je voor dat je een wereld van creatieve samenwerking binnen handbereik hebt, waar designers elkaar ondersteunen en inspireren. Maak kennis met SPARK - dé app die ontwerpers samenbrengt voor grensverleggende projecten en ongekende groeikansen.

SPARK is de ultieme ontmoetingsplaats voor ontwerpers van alle niveaus en disciplines. Meld je aan en ontdek een levendige gemeenschap van gelijkgestemde creatievelingen die klaar staan om hun vaardigheden te delen en samen te werken aan prachtige kansen/projecten. Of je nu een ervaren professional bent die op zoek is naar nieuwe uitdagingen of een beginnende ontwerper die wil leren en groeien, je vindt hier altijd een plek om je talent te laten schitteren.

Met SPARK kunt u uw eigen portfolio gemakkelijk beheren en presenteren aan een groot publiek van potentiele samenwerkingspartners (designers) en met één druk op de knop kun je je profiel delen op andere kanalen om zo potentiële klanten te bereiken. Laat uw creatieve werk schitteren op uw persoonlijke portfolio-pagina en laat anderen kennismaken met uw unieke stijl en expertise. Of het nu gaat om grafisch ontwerp, illustratie, webdesign of iets daartussenin, uw portfolio zal zeker opvallen. Wij zorgen er wel voor dat andere jouw werk te zien krijgen.

Ontdek een eindeloze stroom van inspiratie op de "Voor Jou" pagina van Spark. Blader door boeiende portfolio-items van andere ontwerpers en laat je creativiteit de vrije loop terwijl je nieuwe ideeën opdoet en trends ontdekt. En wie weet, misschien kom je wel een project tegen dat perfect aansluit bij jouw vaardigheden en interesses, of (nog beter) andersom. Misschien wordt jij wel benaderd.

***

### Programma van Eisen voor de SPARK-app:

1. **Gebruikersregistratie en Profiel:**
   - Gebruikers moeten zich kunnen registreren met een e-mailadres of via sociale media.
   - Gebruikersprofielen moeten informatie bevatten over de ervaring, vaardigheden en specialisaties van de ontwerper.
   - Mogelijkheid om een persoonlijk profiel te bewerken en aan te vullen met portfolio-items.

2. **Ontdekken en Samenwerken:**
   - Een gebruiksvriendelijke interface voor het ontdekken van andere ontwerpers, ongeacht ervaringsniveau of discipline.
   - Functionaliteit voor het maken, zoeken en deelnemen aan samenwerkingsprojecten.
   - Ingebouwde communicatietools om gemakkelijk te overleggen en te plannen binnen samenwerkingsprojecten.

3. **Portfolio Management:**
   - Mogelijkheid voor ontwerpers om hun portfolio gemakkelijk te beheren en aan te vullen.
   - mogelijkheid voor ontwerpers om makkelijk je portfolio te delen via andere social media kanalen.

4. **Inspiratie en Trends:**
   - Een "discover" pagina portfolio-items en trends.
   - Mogelijkheid om favoriete ontwerpers te volgen en op de hoogte te blijven van hun recente werk. (willen we dat je mensen kan volgen? komt er dan sociale druk)
   - Mogelijkheid om een werk geinteresseerd te vinden en dat andere mensen kunnen zien wat jij leuk vind

5. **Directe Communicatie:**
   - Het is belangrijk om een match knop te maken 
   - Mogelijkheid om na het matchen een knop is waarbij je makkelijk elkaar contacten kunt toevoegen in de contacten app

6. **Notificaties en Alerts:**
   - Pushmeldingen voor nieuwe matches binnin de website. 

7. **Veiligheid en Privacy:**
   - beveiligingsmaatregelen om de gegevens van gebruikers te beschermen.
   - Duidelijke privacy-instellingen waarmee gebruikers de zichtbaarheid van hun profiel en portfolio kunnen beheren. (maken we hier nog een component van en veranderd er ook iets echt daadwerkelijks in de code? )

9. **Feedback en Beoordelingen:**
   - Functionaliteit voor gebruikers om feedback te geven en elkaar te beoordelen na voltooide samenwerkingsprojecten.
   - Transparante beoordelingssystemen om de reputatie van ontwerpers te benadrukken.
A: feedback moet prive blijven. 

10. **Ondersteuning en Hulp:**
    - Toegankelijke klantenondersteuning voor het oplossen van problemen en het beantwoorden van vragen. (help pagina maken ) 
    - Duidelijke gebruikershandleidingen en tutorials om nieuwe functies te introduceren. (lading pagina, of doen we ook nog als iemand voor de eerste keer in ingelogt) 

***

### Job stories 

Wanneer ik_ een ontwerper ben, _wil ik_ mijn talent tonen en mijn portfolio uitbreiden, zodat ik nieuwe mogelijkheden kan ontdekken om te groeien en samen te werken met andere ontwerpers en creators op SPARK.

_Wanneer ik_ een ontwerper ben die op zoek is naar projecten, _wil ik_ SPARK gebruiken om andere professionals te ontdekken en samen te werken aan projecten, op basis van mijn ervaringsniveau.

_Wanneer ik_ een ontwerper met een uitgebreid portfolio heb,_ wil ik_ mijn werk gemakkelijk kunnen beheren en delen met potentiële samenwerkingspartners en klanten, zodat ik mijn stijl en expertise kan laten opvallen en de kans op een opdracht kan vergroten.

_Wanneer ik_ inspiratie zoek, _wil ik_ de "For you" pagina op SPARK gebruiken om portfolio van andere ontwerpers te bekijken, nieuwe ideeën op te doen en mogelijk een project te ontdekken die bij mijn vaardigheden en interesses passen.

_Wanneer ik_ opzoek ben naar een goeie communicatie middel voor ontwerpen, _wil ik_ SPARK gebruiken om gemakkelijk in contact te komen met andere ontwerpers voor het delen van feedback, het bespreken van samenwerkingen en het opbouwen van een netwerk over de hele wereld.

_Wanneer ik_ mijn ervaring wil vergroten, _wil ik_ SPARK gebruiken om de vonk van inspiratie en motivatie om te zetten in daadwerkelijk werk en echt daadwerkelijk opdrachten te kunnen vinden die echt bij mij passen.





<img width="983" alt="Screenshot 2024-03-24 at 21 11 59" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/9653e859-f2d9-4d89-8810-774d1127a3fa">





## C. Prototypen en uitwerken
> (1) Maakt passende prototypes als onderdeel van het iteratief ontwerpproces <br>
> (2) Combineert onderbouwd principes, conventies en best-practices op het gebied van vormgeving, interactie en techniek om een ontwerp
uit te werken
<img width="909" alt="Screenshot 2024-04-09 at 11 03 24" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/1fcd9851-efef-4eae-acb4-f205c0ef0785">







### Schermschetsen

Voordat we in de code zijn gedoken, hebben we als team in Figma schermschetsen gemaakt waarin we de structuur, layout en functionaliteit van de website hebben vastgesteld. Gedurende het project hebben we Figma ook gebruikt om te gemakkelijk experimenteren met nieuwe pagina's, vormgeving of content. Hieronder zie je voorbeelden van schermontwerpen. Voor een volledige weergave, gebruik de volgende link: [Figma File](https://www.figma.com/file/L8zYhrHdHj6mJAQhZMukHX/Het-WonderTeam---App?type=design&node-id=0-1&mode=design&t=Fk7aEY9FajODry4U-0)


<img width="275" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/0227b92b-54bf-4412-99ae-5a37f6d6be83">
<img width="275" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/9e8a1818-4d6c-43ea-a27f-baf2ec6927c3">
<img width="275" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/e75f252c-8b1c-418c-b506-39c010ea97a5">

*** 

### Stijlblad

![Styleguide](https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/9af59901-ee60-474d-8ca4-86cd1472e128)

***

### Progressie per week 

#### Week 1 

Deze eerste week van het project stond voornamelijk in het thema van introductie, waarbij alle aspecten van de opdracht zijn behandeld.
Daarnaast hebben we ons geheugen van HTML, CSS en JavaScript opgefrist en zijn we dieper in de theorie gedoken. Dit gebeurde door de kennisbank te bestuderen en de bijbehorende opdrachten te maken. Onderwerpen die we hebben behandeld zijn variabelen, datatypen, logica, arrays, functies, objecten, loops, import/export, JSON en fetch. 
***

#### Week 2

Tijdens week 1 was ons al verteld dat het project vanuit twee rollen kan worden vervult: back-ender of front-ender. In week 2 kregen we van beide specialisaties een basis- en verdiepingsles. Hieronder zie je wat ik heb geleerd.

**Back-end**: HTTP request, command line, NPM & NodeJS, Node Modules, Data API, express, routes, static, templating engine <br>
**Front-end**: API basics, empty & loading state, lijstjes met ListJS

***


#### Week 3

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

<img width="660" alt="Screenshot 2024-03-10 at 13 09 11" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/8df787e9-148d-4412-b4d2-ea4d1475e2ad">

***

#### Week 4

Les 4.1 begon met een kleine opfrissing over de theorie van voorgaande lessen maar daarna volgde een uitgebreide uitleg over MongoDB databases. Er is besproken waar ze voor gebruikt kunnen worden, hoe je ze aanmaakt & koppelt aan je code en wat je er vervolgens mee kunt doen. Bijpassende termen die ik heb geleerd zijn find, findOne, insertOne, update of delete. 

Vervolgens had ik samen met Mike, de andere back-ender van onze groep, een database aangemaakt via MongoDB. Onze gegevens hebben we in een .env geschreven en natuurlijk! vermeld in de .gitignore (was eerste keer fout gegaan :)). Om connectie te maken met deze database gebruikte we de code snippet die al voor ons op GitHub stond. Zie hieronder.

<img width="1068" alt="Screenshot 2024-03-10 at 13 25 51" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/ddb59502-c490-48fb-8a86-882b51d27723">

Deze week hebben we ook als groepje ook ons concept en de flow aangescherpt. Zo waren we in staat om de verschillende componenten van de website te identificeren en te verdelen per persoon. Uit het overleg is gekomen dat ik het Sign-in / sign-up component ga verzorgen. Dit is een typisch back-end onderdeel, waarbij ik informatie naar de database kan sturen en ophalen. Ik was gelijk begonnen met het ontwerpen van de twee schermen in onze huisstijl. 

<img width="400" alt="Screenshot 2024-03-10 at 13 25 51" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/fbda3e31-47ac-45a5-a6f8-2421d2156009">
<img width="400" alt="Screenshot 2024-03-10 at 13 25 51" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/61b22bf1-f32f-4e07-9a5e-cc3e3fe7a49e">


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

***

#### Week 5




***

#### Week 6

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

***

#### Week 7

Deze week ben ik begonnen met het gebruik van express session. Hoe ik hier onderzoek naar heb gedaan vind je bij competentie A. Bij het aanmaken en inloggen van een account wordt nu een session.user aangemaakt, waar later data uit kan worden gehaald. 

<img width="798" alt="Screenshot 2024-03-25 at 12 51 56" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/424d0722-9fc5-4ad8-9860-d364de17eefe">

Onderaan zie je hoe een volgende pagina wordt gerenderd en de gegevens uit de session worden meegegeven. Deze data wordt op de nieuwe pagina weer opgehaald in de nav-bar. Op deze manier toont er een juiste profiel-foto en username van de gebruiker. 

<img width="908" alt="Screenshot 2024-03-25 at 12 54 14" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/bcd62fd0-26de-4938-b610-cf397187f579">
<br>
Standaard staat er nu dus log in in de nav bar, maar zodra je inlogt verschijnt de profielfoto en username.
<br>
<img width="1512" alt="Screenshot 2024-03-28 at 11 34 08" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/698a0339-67ec-4f2a-9d27-ee0f18f29455">

***

#### Week 8

In deze laatste week van het project waren er nog een paar kleine concepten die ik graag wilde realiseren. Allereerst wilde ik bij een project aantonen welke gebruiker hem heeft aangemaakt. Dat was me vrij snel en eenvoudig gelukt door een nieuwe property toe te voegen aan het object.

`creator: req.session.user.username` <br>

Op deze manier verschijnt de username van de gebruiker bij het project (zie foto hieronder). Dit creëerde ook de mogelijkheid om een andere functionaliteit te realiseren. Voor de profielpagina hadden we namelijk ook het idee om alle projecten die door die gebruiker zijn aangemaakt daar opnieuw te tonen. Hiervoor kan ik dezelfde techniek gebruiken als op de projecten-pagina maar dan alleen filteren op gebruiker.

<img width="907" alt="Screenshot 2024-04-03 at 22 28 48" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/3b5aa1fb-6562-4d03-986c-9bbc109a4140"><br>

In regel 122 zie dat de array van projecten wordt gefilterd op projecten waarvan de creator gelijk is aan de username van de gebruiker. 

Een ander ding dat al enige tijd op mijn to-do lijstje stond en ik eigenlijk al een paar keer had geprobeerd te maken, is het uploaden van meerdere foto's bij het aanmaken van een project. Tot nu toe kon je slechts 1 foto uploaden terwijl we wel 6 plaatjes hadden staan bij het project. Nu zag je dus 6 keer dezelfde foto. Om dit aan te passen heb ik de volgende dingen veranderd. 

*  `<input type="file" name="images" accept="image/*" required multiple>` multiple toegevoegd in de file input 
*  .post('/send-request', upload2.array('images', 6) ,addRequest) route functie aangepast naar array ipv single 
*  const images = req.files.map(file => file.filename); variabel aangemaakt van de foto's en deze ingevuld in het project object

Alle drie de toevoegingen die ik hierboven heb besproken zijn terug te vinden in de afbeelding hieronder. 

<img width="1485" alt="Screenshot 2024-04-03 at 22 47 41" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/80bc23a7-8324-42d0-aadd-118f454b8b8a">


<img width="983" alt="Screenshot 2024-03-24 at 21 11 59" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/9653e859-f2d9-4d89-8810-774d1127a3fa">








## D. Evalueren
> (1) Evalueert of het prototype beantwoordt aan randvoorwaarden <br>
> (2) Is bekend met evaluatiemethoden en -technieken en zet deze in overleg in om een ontwerp te verfijnen en valideren.

<img width="909" alt="Screenshot 2024-04-09 at 11 04 55" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/a68802ec-d097-4835-ad15-f7782c80594c">

<img width="911" alt="Screenshot 2024-04-09 at 11 05 10" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/f6a8f8bb-a89a-4034-b5de-754c79164404">

Tijdens het project hebben we ons regelmatig afgevraagd of ons prototype voldoet aan de gestelde randvoorwaarden. Hieronder staan de vragen die we onszelf op verschillende momenten hebben gesteld om te beoordelen of ons product aan deze voorwaarden voldoet:

* Kan de code eenvoudiger geschreven worden?
* Zijn alle pagina's responsive?
* Is de website / de data van de gebruikers veilig?
* Is dit de beste oplossing voor dit specifieke doeleinde?
* Draagt deze functionaliteit bij aan het doel van de gebruiker?
* Zijn er geen ongebruikte stukjes code?
* Past deze vormgeving bij de doelgroep?
* Voldoet de code aan de code standaarden van ons groepje?

Daarnaast hebben we gedurende het project gebruik gemaakt van verschillende evaluatiemethoden en -technieken om ons ontwerp te verfijnen en te valideren. Voorbeelden hiervan zijn: 

* Peer reviews: Door elkaars werk te bekijken en te bespreken konden we waardevolle tips geven en verbeteringen toepassen.
* Code reviews: Door regelmatig elkaars code te controleren konden we ervoor zorgen dat deze aan onze code standaarden voldeed en dat mogelijke fouten werden opgezocht en opgelost.

Door deze evaluatiemethoden en -technieken in te zetten hebben we ons ontwerp kunnen verfijnen en valideren, en hebben we ervoor gezorgd dat ons prototype aan de gestelde eisen en verwachtingen voldoet.


###





<img width="983" alt="Screenshot 2024-03-24 at 21 11 59" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/9653e859-f2d9-4d89-8810-774d1127a3fa">








## E. Samen ontwerpen
> (1) Geeft en herkent constructieve feedback, verwerkt feedback en vraagt hulp waar nodig <br>
> (2) Werkt in teamverband, is bekend met verschillende rollen en disciplines en kan dat proces omzetten naar het vertalen van het eindproduct naar de doelgroep

<img width="909" alt="Screenshot 2024-04-09 at 11 05 41" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/5e7ae23f-986b-468b-ae36-24b91c13dc2d">

<img width="911" alt="Screenshot 2024-04-09 at 11 06 08" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/34ec020f-9109-4c4f-9b63-9bf5ad111a49">





### Resultaat feedback-sessies

* leg niet te veel nadruk op semantische code (wel mee beginnen daarna zijn classes prima)
* begin met een goede mappenstructuur en begin vanuit daar te branchen
* zorg voor een goede git-strategie door regelmatig te committen en te branchen / mergen
* stel duidelijke code-standaarden op binnen het team

***

### Git strategie 

In het begin hadden we niet echt duidelijke afspraken gemaakt over het gebruik van GitHub en liepen toen op een gegeven moment ook tegen problemen aan. We trokken snel aan de rem en gingen even terug naar de basics. De hele mappen structuur was rommelig dus die hadden we opgeschoond in de main zodat iedereen vanuit daar kon branchen. 

![Screenshot 2024-04-03 at 21 00 19](https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/8496c8fd-a96c-4745-84a2-840ebcff0504)
###
Voor de verschillende componenten maakte we aparte branches aan en gingen deze met elkaar mergen zodra ze compleet waren. 
###  
<img width="794" alt="Screenshot 2024-04-03 at 21 05 34" src="https://github.com/Estherzoetelief/Team3ProjectTech/assets/144062046/1b969cad-d8da-44c4-8fdd-a9c8d825fae5">

Zoals je hierboven kunt zien hebben we als team goed gewerkt via GitHub, waarbij we veel hebben gebranched (25 in totaal dacht ik), consistent zijn geweest met commit(messages), meerdere pull requests zijn goedgekeurd en ook merge conflicts zijn opgelost. 

***

### Mijn rol 

Naast dat iedereen zijn eigen component(en) had gekregen, hadden we als team niet specieke rollen opgesteld. Toch merk je dat gedurende het project teamgenoten bepaalde taken op zich nemen. Als ik terugkijk naar de afgelopen weken denk ik dat hetzelfde voor mij geldt. Ik denk dat ik een beetje de 'samenvoeger' van ons groepje was, die het uploaden van je nieuwste features naar github stimuleerde en ervoor zorgde dat de code van de verschillende teamgenoten samenkwamen tot één geheel. Dit was voor iedereen fijn en voor mij in het specifiek omdat voor het gebruik van sessions of andere back-end code, het prettig was om door de verschillende pagina's te kunnen navigeren. Daarnaast merkte ik dat ik door deze 'rol' erg betrokken en geïnteresseerd was in het werk van mijn teamgenoten. Op deze manier heb ik het "merge-proces" geprobeerd te coördineren om zo bij te dragen aan ons team en het eindproduct. 



