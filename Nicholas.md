# Logboek
## Week 1
> De eerste week was ik vooral herhaaloefeningen aan het doen om weer een beetje in te komen als frontender.

## Week 2
> In de tweede week maakten we groepjes en was ik met mijn groepje bezig met brainstormen over een unieke matchingsapplicatie. Uiteindelijk kwamen we op een goed idee: een matchingsapplicatie voor designers. Iedereen kreeg een pagina of functionaliteit toegewezen. We maakten een gezamenlijke Figma-bestand aan en begonnen daar onze pagina's te designen en zo ontstond er een stijlguide.

## Week 3
> Deze week heb ik een structurele basis neergezet voor de discoverpagina. Verder ben ik gaan onderzoeken welke micro-interacties/animaties ik wil gaan implementeren. Voor de detailpagina wil ik een 3D tilt mouse effect gebruiken op de afbeelding en heb hier alvast een werkend prototype van gemaakt. Echter liep ik wel tegen een probleem aan: het lukte mij niet om deze afbeelding 'sticky' te maken, terwijl dit mij vrij makkelijk leek. Ook heb ik geëxperimenteerd met een mouse tracking effect op de discoverpagina. Dit werkte enigszins wel alleen paste niet helemaal bij de gebruiksdoeleinden, dus ik heb dit achter wegen gelaten. De stappen hierna zijn verder onderzoeken welke micro-interacties/animaties ik nog ga implementeren, de pagina's stijlen en het koppelen aan de data API's.

## Week 4
> Deze week heb ik onze applicatie gekoppeld aan de Unsplash API. Op de discoverpagina worden nu elke keer 30 willekeurige afbeeldingen dynamisch ingeladen. Verder heb ik de navbar gemaakt. Ik heb hierbij een mouse tracking effect gemaakt met 'sparkles'.

## Week 5
> Deze week heb ik er voor gezorgd dat de geklikte afbeelding op de discoverpagina te zien is op de detailpagina. Daarna heb ik de rest van de detailpagina gestijld. Bij het stijlen maakte ik verzonnen tags die de afbeelding zou kunnen hebben. Ik vroeg me toen af of deze tags kunnen corresponderen met de afbeelding. Hetzelfde geld voor de titel. Dit ga ik later nog verder onderzoeken, want dat is een interessante toevoeging alleen heeft niet super veel prioriteit.

## Week 6
> Deze week ben ik vooral bezig geweest met het herschrijven en samenvoegen van mijn code. Mijn CSS was namelijk verdeeld over twee bestanden, dus deze heb ik samengevoegd. Ook gebruikte ik nog te veel div's, terwijl dit sections moesten zijn. Verder was mijn Javascript in ES5 geschreven, dus dit heb ik omgezet naar ES6.

> Daarnaast ben ik bezig geweest met de like-functie. Wanneer je nu over een afbeelding hovert van de discoverpagina, verschijnt er in die afbeelding rechtsboven een like-button. Wanneer je hier op klikt, wordt het hart icoon in de navbar rood en groter voor een seconde. Ik wil hier nog aan toevoegen dat wanneer je op like-button klikt dat het icoon verandert, zodat je kan zien dat deze afbeelding is geliket.

## Week 7
> Deze week heb ik mijn pagina's responsive gemaakt. Op de discoverpagina werden de afbeeldingen al responsive getoond. Het ging hier dus vooral om de navbar. De navbar heb ik responsive gemaakt door bij het breekpunt van een tablet, 'width: 1024px', alleen het logo Spark te laten staan en de rest van de links op 'display: none;' gezet. Het hamburger icoon heb ik juist weer op 'display: block;' gezet. Ik heb een tweede menu gemaakt voor tablet formaat of kleiner, en deze 'translateX: -110%;', zodat je deze niet ziet. Wanneer je op het hamburger icoon klikt 'translateX: 0;', zodat het menu wordt getoond. Ik heb nog geprobeerd om deze twee menu's als een menu te schrijven, zodat dit semantisch er beter uit zag in html, maar dit was me niet gelukt. Ik heb hier de links met het iconen verticaal gecentreerd met bovenaan het profiel.

> Verder heb ik op de detailpagina de imageContainer en de textContainer bij het breekpunt van een mobiel, 'width: 768px;' onder elkaar gezet i.p.v. naast elkaar, zodat de informatie beter getoond wordt.

## Week 8
> Deze week ben ik verder gegaan op deze like-functie. Eerst had ik het zo gemaakt dat wanneer op de like-button van een afbeelding klikt, dat de like-button veranderde van een hart icoon naar een check icoon, zodat je weet dat je 'm hebt geselecteerd. Deze veranderde weer terug naar een hart icoon als je 'm deselecteert. Ook kreeg het hart icoon in de navbar een kleine animatie. Dit heb ik een beetje aangepast, want ik vond de animatie van het hart icoon in de navbar niet passen bij de uitstraling van onze applicatie.

> Ik heb de like-button een outline van een heart icoon gegeven en wanneer je deze selecteerd wordt deze ingevuld. Ik heb ik in het hart icoon in de navbar een getal neergezet en deze houdt bij hoeveel afbeeldingen er zijn geliket.

> Verder heb ik hiermee ook geprobeerd een wishlist pagina aan te maken waarbij alle gelikete afbeeldingen te zien zijn. Het was me gelukt om de afbeeldingen te laten zien, maar het lukte me niet om deze afbeeldingen te deselecteren en om dit ook goed te vertalen naar het getal in de navbar. Dit was me wel gelukt als ik meer tijd had, maar ik wilde in de laatste week niet allemaal nieuwe componenten toevoegen. Ik wilde me vooral gaan focussen op het afronden.