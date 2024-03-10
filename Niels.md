# Week 1
# Week 2
# Week 3

## Verslag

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

