# 🔎 Analyseren
In sprint 20 heb ik voor mijn individuele opdracht verder gewerkt aan Plantswap. Ik heb gekeken welke issues nog openstaan waar ik aan kan gaan werken deze sprint. Deze issues heb ik gerangschikt op prioriteit volgens de Moscow-principe zodat ik weet welke issues meer van belang zijn en welke minder. Vervolgens heb ik deze issues toegevoegd aan het project board.
 Ook heb ik een aantal nieuwe issues toegevoegd zoals een account kunnen aanmaken en in kunnen loggen en het toevoegen van een dark mode. Omdat ik dit nog niet eerder had gedaan en het mij een uitdaging leek.

# 🎨 Ontwerpen
Na de analysefase ben ben ik de ontwerpfase ingegaan. Omdat er met de profielpagina een nieuwe pagina bij is gekomen, heb ik daarvoor een ontwerp gemaakt. Ik heb eerst met pen en papier een schets gemaakt daarna ben ik in Figma verder gegaan. Voor mijn teamopdracht, Shoesight, heb ik meer schetsen en ontwerpen gemaakt omdat dat project nog in de beginfase zit. De opdrachtgever had namelijk nog geen goed beeld van hoe de website er uit moet komen te zien. 

### Analoge schets
<img height="450" src="https://github.com/Finnvb/buurtcampus-oost/assets/26089533/f1d55392-1162-41dd-b76d-036f74a83484">

### Figma prototype
[Plants Swap profielpagina](https://www.figma.com/proto/3Rbg5OhR9FxrMH6mKOt7oA/Plant-Swap?type=design&node-id=1-2&scaling=min-zoom&page-id=0%3A1)


# 🔨 Bouwen

### Account aanmaken/inloggen

`Auth-form` is een component dat ervoor zorgt dat je met een formulier in kan loggen of een account kan aanmaken met authenticatie. 
Als eerste worden de benodigde dependencies geïmporteerd van React en Next en wordt er een CSS module geïmporteerd voor de styling.
De functie `createUser` is een asynchrone functie die een `POST request` stuurt naar endpoint "/api/auth/signup" met de opgegeven e-mail en password. Het verwacht een JSON response en gooit een foutmelding als de response niet succesvol is. 
In AuthForm worden een aantal const variabelen aangemaakt: `isLogin`, `router`, `emailInputRef`, `passwordInputRef`. isLogin is een boolean waarde die kijkt of de gebruiker in de inlogmodus zit (true) of de signinmodus (false). Router is een variabele die de instance van Next.js-router opslaat. En als laatste worden twee variabelen aangemaakt die gebruik maken van useRef en zo toegang krijgen tot de waardes die zijn ingevoerd in de inputvelden.
`switchAuthModeHandler` is een callback functie die de isLogin variabele verandert als de gebruiker op "Create new account" of "Login with existing account" klikt.

De functie `submitHandler` is een asynchrone functie die het formulierinzending behandelt wanneer de gebruiker op de knop "Login" of "Create Account" klikt. Met `event.preventDefault()` wordt er voorkomen dat de pagina wordt ververst. Vervolgens worden de waarden opgehaald die door de gebruiker zijn ingevoerd in de inputvelden.

Als isLogin true is (inlogmodus), roept het de signIn functie aan uit de "next-auth/react" library met de "credentials" provider en de ingevoerde email en password. Als er geen foutmelding is, wordt de gebruiker doorgestuurd naar de homepage met behulp van router.replace("/").
Als isLogin false is (aanmeldingsmodus), probeert het een nieuwe gebruiker aan te maken door de `createUser` functie aan te roepen. Het wacht op het resultaat en geeft in de console aan of het succesvol was of niet.

[Auth-Form code](https://github.com/Finnvb/buurtcampus-oost/blob/main/plantswap/components/auth/auth-form.js)

`Signup.js` is een server-side handler functie verantwoordelijk voor het afhandelen van een POST request. Als eerste worden de functies `hashPassword` en en `connectToDatabase` geïmporteerd. hashPassword zorgt ervoor dat de ingevoerd password wordt omgezet in een reeks van letters en cijfers. En connectToDatabase maakt verbinding met de database op `MongoDB`. Via de parameters krijgt de handler functie toegang tot de `request` en `response` object.  Als de method die de req meestuurd geen POST request is wordt de code vroegtijdig gestopt. 

De email en password waardes worden met `destructuring` uit de `data` variabele gehaald. En wordt er validatie uitgevoerd op de variabelen. Er wordt gekeken of password langer is dan 7 tekens, of de email een “@” bevat etc. Als dit niet het geval is wordt er een JSON response code gestuurd met een statuscode van 422 (invalid input). 
Er wordt verbinding gemaakt met de database door connectToDatabase aan te roepen. Het returnt een `MongoDB-client` die wordt opgeslagen in de client variabele. Met behulp van de `client` variabele wordt er toegang verkregen tot de database via `client.db()`.
Er wordt gezocht naar een bestaande gebruiker met behulp van de `findOne` method van de `users collectie` in de database. 
Als er al een gebruiker bestaat, wordt er een JSON response teruggestuurd met de bericht “User already exists”.
Als er geen bestaande gebruiker is, wordt het wachtwoord gehasht met behulp van `hashPassword`.
Er wordt een nieuwe gebruiker gemaakt door de `insertOne` method op de users collectie in de database aan te roepen. De email en het gehashte password worden in de `database` opgeslagen.
De databaseverbinding wordt vervolgens gesloten door `client.close()` aan te roepen.

[signup handler code](https://github.com/Finnvb/buurtcampus-oost/blob/main/plantswap/src/pages/api/auth/signup.js)

[hashPassword](https://github.com/Finnvb/buurtcampus-oost/blob/main/plantswap/lib/auth.js)

[connectToDatabase ](https://github.com/Finnvb/buurtcampus-oost/blob/main/plantswap/lib/db.js)

Als je eenmaal een account hebt aangemaakt en bent ingelogd krijg je toegang tot de profilepage. Hier kun je je gegevens terugvinden zoals je email en kun je je favoriete stekjes terugvinden.

### Filter

Op de overviewpage vind je een overzicht van alle stekjes. Om specifieker te zoeken naar een stekje heb ik een filter toegevoegd. Zo kun je filteren op moeilijkheidsgraad. Ook kun je zoeken naar een bepaald stekje door de naam van dat stekje in te typen. 

De selectedFilters state vertegenwoordigt de geselecteerde filteropties en de filteredItems state vertegenwoordigt de items die overeenkomen met de geselecteerde filters.
Het filterarray bevat de filteropties ("Makkelijk" en "Uitdagend").

Wanneer op een filterknop wordt geklikt wordt `handleFilterButtonClick` aangeroepen, deze functie controleert of de geselecteerde categorie al in de array selectedFilters staat. Als dat zo is, wordt de categorie uit de array verwijderd; anders voegt het de categorie toe aan de array.
De useEffect hook wordt gebruikt om de functie filterItems te activeren wanneer de status van selectedFilters verandert.
De `filterItems` functie filtert de `stekjes array` op basis van de geselecteerde filters. Als een filter geselecteerd is wordt de stekjes array gefilterd op basis van de categorienaam. De `tempItems` array wordt vervolgens met de flat method tot een enkele array gemaakt met gefilterde stekjes. 
In de return worden de gefilterde items weergegeven in de UI. 

[Filter code](https://github.com/Finnvb/buurtcampus-oost/blob/main/plantswap/src/pages/overview/index.js)


### Dark mode

Het leek mij een leuk idee om een dark mode theme toe te voegen aan Plantswap. Met de `DarkModeToggle` functie zorg ik ervoor dat de voorkeur voor light of dark mode in `localStorage` wordt opgeslagen.

De useState hook wordt gebruikt om de darkMode state bij te houden. Het begint met de waarde false, wat betekent dat de donkere modus niet is ingeschakeld. Er zijn twee useEffect hooks. De eerste hook wordt geactiveerd wanneer de darkMode state verandert. De tweede hook wordt uitgevoerd wanneer het component voor het eerst wordt gemonteerd ("mount" effect).

De `themeCheck` functie controleert de huidige theme en past dark mode toe indien nodig. Deze functie wordt gebruikt door beide useEffect hooks.
De `themeCheck` functie controleert eerst of er een waarde "dark" is opgeslagen in localStorage. Als dat het geval is, wordt de CSS class "dark" toegevoegd aan het `document.body` element en wordt darkMode ingesteld als true.

Als er geen waarde "dark" is opgeslagen in localStorage, wordt gekeken of het besturingssysteem van de gebruiker de voorkeur geeft aan een donker kleurenschema. Dit wordt gecontroleerd met behulp van de window.matchMedia methode en de media-query "(prefers-color-scheme: dark)". Als het besturingssysteem de donkere modus verkiest, wordt de CSS class "dark" toegevoegd aan het document.body element en wordt darkMode ingesteld als true.
Als geen van beide voorwaarden waar is, wordt de CSS-classe "dark" verwijderd van het document.body element en wordt darkMode ingesteld als false.

[DarkModeToggle code](https://github.com/Finnvb/buurtcampus-oost/blob/main/plantswap/lib/darkMode.js)

# 🗿 Integreren
Voor het integreren van dit project heb ik weer gebruik gemaakt van [Vercel](https://vercel.com/). Vercel is snel om op te zetten en gemakkelijk om te gebruiken. Om MongoDB te kunnen gebruiken voor het opslaan van users moest ik een nieuwe environment variable toevoegen. Deze variable bevat de URL van de database waar verbinding mee wordt gemaakt.

[Live versie](https://buurtcampus-oost.vercel.app/)
# ♨️ Testen
In sprint 20 is er een nieuwe pagina bijgekomen, namelijk de profielpagina. Ik heb deze pagina getest op performance en accessibility door middel van een Lighthouse check.

### Performance

De performance kan nog worden verbeterd door te kijken naar hoe de Largest Contentful Paint(LCP) wordt ingeladen. Nu worden de images van favorieten met  lazy loading gerenderd wat ervoor zorgt dat de inhoud van de LCP wordt vertraagd. Door lazy loading te optimaliseren wordt de LCP sneller ingeladen. Ook door te kijken naar back/forward cache (bfcache) kan de performance verbetert worden. Dit zorgt voor een snellere navigatie tussen pagina's.

<img width="600px" src="https://github.com/Finnvb/buurtcampus-oost/assets/26089533/56d46dda-a282-4ce3-999f-459c0fb0230e"/>
<img width="600px" src="https://github.com/Finnvb/buurtcampus-oost/assets/26089533/c3af7749-ff62-499d-9e02-a8a97dff1b03"/>

### Accessibility 

De accessibility kan nog verbeterd worden door de kleurcontrast van de oranje navlinks op de groene achtergrond te verbeteren. Ik heb de oranje navlinks verandert naar wit. Ook heb ik getest of alle links bereikbaar zijn met de tabtoets. De button waarmee je verandert naar dark mode werd overgeslagen aangezien het een label was. Dit heb ik verandert naar een button.

<img width="600px" src="https://github.com/Finnvb/buurtcampus-oost/assets/26089533/5d244ce0-66ce-4b97-8001-fad0b9e11a81"/>

### User Testing

Ik heb ook een aantal user tests uitgevoerd. Ik heb aan een aantal mensen gevraagd of zij mijn website willen testen. Voor de user tests heb ik een aantal scenario's bedacht die de gebruiker moet gaan uitvoeren. Ik heb de scenario's voorgelegd aan de gebruiker en vervolgens geobserveerd hoe de gebruiker het uitvoert. 

### Scenario's

- Je wilt een account kunnen aanmaken en in kunnen loggen met dat account.
- Je wilt een stekje kunnen toevoegen aan je favorieten en die kunnen terugvinden in je profiel.
- Je wilt de thema kunnen veranderen van light naar dark mode.


### Bevindingen

- Bij het aanmaken van een account wordt niet aangegeven of het gelukt is of niet. Er moet feedback komen naar de gebruiker of een account wel of niet met succes is aangemaakt. 
- Hetzelfde geldt zodra je op de button `add to favorites` klikt. Laat aan de gebruiker weten dat een stekje is toegevoegd aan je favorieten.
- Het veranderen van thema was makkelijk om uit te voeren. De dark mode theme kon er beter uitzien qua kleuren.

