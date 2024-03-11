# Teamoverleg 1 design keuzes 

We hebben met front end gekeken naar hoe we de style Guide gaan opschrijven. We hebben de lesmatriaal gelezen en gekeken voor welke opties we gaan kiezen. We hebben besloten om ons aan deze voorwaardes te voldoen: https://github.com/ryanmcdermott/clean-code-javascript Ook hebben we nogmaals naar de figma gekeken en zijn we helemaal opnieuw de happyflow

Ook hebben we informatie gekregen over hoe we de website nog semantischer opbouwen.

Als eerste moeten we goed rekening houden met em en rem en %. A: VW voor titels. derest voor em en rem. Geen percentage het liefste.
daarnaast moeten we media query's gebruiken. En eerst beginnen met een telefoon en vanaf daar dus mediaquery bouwen voor een groter scherm. A: alles moeten we responsive maken. Duidelijke focus ligt op desktop. ( tablet, doen we later). maten voor media quire in de style guide.
Ook moeten we bedenken of we flexbox of grid willen gebruiken ( kleine dingen flexbox, groter grid)
Daarnaast moeten we kiezen es5 of es6 willen gebruiken.
-maken we nog een favorite knop? A: vind ik leuk knop moet dat openbaar? alleen maken als we daar tijd voor hebben.

kunnen we filtereren en sorteren, wat voor api's hebben we hiervoor nodig A: we kunnen alles sorteren, front end moet hier bedenken wat we willen sorteren en coderen. back end zet het in de data base.
kunnen we volgen en volgers krijgen
a: we willen mensen niet judgen en je werk zien. We kunnen wel ervaring toevoegen. Dat kan je ook al zien aan de portfolio.

A: als je contact met iemand wil dan komt er een knop met matchen. Als iemand dus met jouw project wil samenwerken. Je kan die dan accepteren.

Dan komt er een knop waarmee je dus iemand snel kan toevoegen aan contacten. Dit kan dus alleen pas als alle twee hebben toegevoegd.

A: ipv volgers dus beoordeling. Er komt op de portfolio A: cookies accepteren is niet nodig.

Ook kregen we bij de instructie te horen dat het dus heel erg belangrijk is om de code zonder css en JS nog steeds te laten werken. Backend is verantwoordelijk voor dat je alsnog een formulier kan laten werken. Frontend is verandtwoordelijk dat je alsnog plaatsjes kan zien.

We kunnen dus statische plaatjes aanmaken die je ziet als Css en JS het niet doen. We kunnen dan dat weghalen zodra JS wel werkt en het ook dus dynamisch te houden. Dit doe je door in de html een regel te schrijven waarin je de node.js blokkeert. Als js werkt haalt hij die regel weg en kan alles ingeladen worden. Als JS niet werkt dan kan dus de statische foto's worden ingeladen en bewerkt worden met css.

A: bij portfolio kunnen we statisch inladen. bij Discover pagina telkens random pagina. ( back end kijkt hierna ).


# Belangrijke pagina's

Portfolio pagina 
persoonlijke request page
explore pagina
request pagina
log in/ sign up

# Belangrijke elementen

match inlog sign up filter

geschreven door Esther

Video voor formulier POST: [Klik hier](https://www.youtube.com/watch?v=DqyJFV7QJqc)

# style guide 

Stijlgids
Maten devices:
Mobiel:  .....px
Desktop: .....px

Basiskleuren:
Background-color:  --primaryblack: #1E1E1E;
White color: -- primarywhite: #F9F7F7
v
border-radius: --borderradius: 30px;

margin


Font-sizes:
Heading 1 =  --heading1:  180px;
Heading 2 =  --heading2: 
Bodytext = --bodytext: 1em;


Font-families: 




class voor eigen Article: naamFunctie targetten in CSS 

Article > section > acticle 

Geen div behalve als het niet anders kan

Id: items die je wilt targetten in JS 

// toevoegen aan elk stukje wat je schrijft, voor css en JS.














60%
30%
10%
@import url('https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,100..900;1,100..900&display=swap');
@import url('https://fonts.cdnfonts.com/css/gt-super-ds-trial');

:root {
    --primaryBlack: #1E1E1E;

    --primaryWhite: #F9F7F7;

    --accentColor: #1700A5;

    --h1-size: 14.00vw;

    --h2-size: 3em;

    --p-size: 1.4em;

    --bodyTextSize: 1em;

    --bodyTextFont: "Montserrat", sans-serif;

    --hFont: 'GT Super Ds Trial', sans-serif;

    --hFontItalic: 'GT Super Ds Trial', sans-serif;
}
