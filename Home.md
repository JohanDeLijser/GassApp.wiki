# Gass App
Een app die ervoor bedoeld is je benzine/diesel verbruik bij te houden en op basis van de gegevens zuiniger te rijden.


Door: Jeroen Frenken en Johan de Lijser

Source Api: [https://github.com/jeroenfrenken/gass-api](https://github.com/jeroenfrenken/gass-api)

Documentation Api: [https://api.gassapp.nl/documentation.php](https://api.gassapp.nl/documentation.php)

## Inleiding
### 1. Doel van de app
### 2. Technische keuzes en onderbouwing
### 3. Duurzaamheidscriteria: Keuzes en onderbouwing
### 4. Design patterns: Keuzes en onderbouwing
### 5. Installeren van de app
### 6. Highlights en lowlights

# 1. Doel van de app
In de wereld van vandaag houden veel mensen zich bezig met de opwarming van de aarde. Een van de grotere factoren wat bijdraagt aan het opwarmen van de aarde is het produceren van CO2 uitstoot. Met deze app willen wij ons richten op het huis/tuin en keuken verkeer.

Een gewoon gezin heeft al snel 2 autos voor de deur staan. Ondanks dat je steeds meer elektrische autos op de weg ziet verschijnen. Hebben de meeste mensen nog steeds een auto met een reguliere verbrandingsmotor. Het verbruik van benzine/diesel is iets waar ook veel mensen mee bezig zijn. Zuiniger rijden wordt steeds belangrijker. Maar naast het kopen van een zuinige auto om vervolgens duurzaam te willen rijden is niet het enige wat je kan doen om ook daadwerkelijk zuinig te rijden. Het bijhouden van je daadwerkelijke verbruik en de bijbehorende uitgaven geeft je een duidelijk overzicht van wat je daadwerkelijk verbruikt en helpt je om vervolgens te kijken hoe je steeds minder kunt gaan gebruiken door bijvoorbeeld je rijstijl aan te passen.

Voor dit duidelijke overzicht van verbruik, hebben wij een oplossing gecreëerd in de vorm van een app. Met deze app is het mogelijk je tankbeurten en gereden kilometers op te slaan. Vervolgens berekent de app wat je verbruikt hebt in de vorm van verschillende stukken informatie op basis van de ingevulde data.

# 2. Technische keuzes en onderbouwing
Voor het bouwen van zowel de Android App als de webservice en api hebben we verschillende technische keuzes gemaakt.

### Android App
De Android App bouwen in Android Studio (dit is een IDE die afgeleid is van IntelliJ) de app is gebouwd door middel van Java voor de code en XML voor de markup. Hierbij maken wij gebruik van diverse standaard classes en functionaliteiten van de Android ontwikkel omgeving. We hebben de apps getest op verschillende versies van Android. Bijvoorbeeld een van de nieuwe versies Android 9.0 maar ook op een versie van Android 5.0.

### Webservice / API
De Webservice hebben we besloten te bouwen in het framework Symfony4. Dit is een wereldwijd gebruikt framework en word zeer goed ondersteund met dagelijks nieuwe features en updates. Er is een enorme community waar je terecht kunt met vragen en of opmerkingen. Dit framework hebben wij zelf vaker gebruikt voor verschillende webapps en of andere apps.
# 3. Duurzaamheidscriteria: Keuzes en onderbouwing
Voor deze opdracht hebben we een aantal duurzaamheidscriteria geselecteerd uit de ISO25010 (https://nl.wikipedia.org/wiki/ISO_25010). Dit zijn standaarden voor duurzaamheidscriteria wereldwijd 

## 1. Beveiligbaarheid (security)
In de app maken we gebruik van verschillende functionaliteiten. De data die de gebruiker invoert wordt door middel van een API opgeslagen in een database van de webservice die we hebben ingericht voor de app. 

### Account
Om de app te kunnen gebruiken heeft de gebruiker een account nodig. Dit account wordt aangemaakt door middel van registreren. De gebruiker voert hierbij zijn e-mailadres, voornaam, achternaam en gewenste wachtwoord in. Het wachtwoord wordt uiteraard opgeslagen in de vorm van encryptie.

### Beveiligings token
Zodra een gebruiker inlogt krijgt deze een beveiligings token toegewezen. Dit token wordt verwijderd zodra de gebruiker uitlogt. Alle functionaliteiten die gebruik maken van de API, dat houd dus in alle functionaliteiten die data van en naar de webservice halen, hebben als authenticatie de beveiligings token nodig. Zodra dit token niet correct is of zodra er geen token bestaat, is het niet mogelijk om data van en naar de webservice te halen. Het is dus onmogelijk om vanuit de app zonder geldig token, en zonder geldig account, data aan te passen of op te halen.

### Image beveiliging
In de api is het alleen mogelijk om fotos op te halen door middel van de token die je krijgt tijdens het inlog process. Als je token niet overeenkomt met de eigenaar van de foto dan zul je de foto ook niet te zien krijgen.

### Server structuur beveiliging
Om ervoor te zorgen dat data die wordt opgeslagen veilig blijft is er gekozen voor een aangepaste server structuur.
![https://github.com/JohanDeLijser/GassApp/blob/develop/Diagrams/server-structuur.png](https://github.com/JohanDeLijser/GassApp/blob/develop/Diagrams/server-structuur.png)
Met deze server structuur is het onmogelijk om tot andere ports toegang te krijgen als 80 en 443 tenzij je op de vpn zit dan heb je toegang tot het private network waar de servers in draaien.

### Fingerprint scanner
Voor extra veiligheid hebben we de fingerprint scanner gebruikt waarmee het mogelijk is om in te loggen. Dit zorgt ook voor gebruiksvriendelijkheid in verband met het snel in kunnen loggen.


## 2. Prestatie-efficiëntie (Performance efficiency)
Het is zeer belangrijk dat de prestaties van de app optimaal zijn. Dit omdat wij als doel stellen dat de gebruiker zodra hij/zij getankt heeft, de app gebruikt om de gegevens te registreren. Dit betekent dat de app snel en responsive moet zijn zodat de gebruiker makkelijk de gegevens kan registreren.

### Slim inrichten van gebruiksfunctie voor prestatie
We hebben ervoor gekozen om de knop voor het toevoegen van een tankbeurt te plaatsen op een plek waar de gebruiker snel kan komen. Vervolgens hebben we ervoor gekozen om de initiële stappen voor het toevoegen van een tankbeurt te limiteren tot enkel de minimale benodigde die op een later moment aangevuld kan worden. Om dit efficiënt te doen is er de mogelijkheid een foto te maken van het bonnetje of het scherm waar de data van de tankbeurt te zien is. De app slaat direct de locatie op en zorgt er voor dat de overige data later ingevoerd kan worden. Dit zorgt voor een snelle flow voor het toevoegen van tankbeurten onderweg.

### HTTP API requests optimaliseren
We hebben een keuze gemaakt de data die wordt opgeslagen en opgehaald uit de webservice door middel van de API te limiteren tot enkel de benodigde data. De overige functionaliteiten die ervoor zorgen dat alle data op de juiste manier getoond wordt hebben we verwerkt in de app zelf. Dit zorgt er voor dat er zo min mogelijk tijd verloren gaat aan het wachten op de server die de data aanlevert. Hierdoor zal ook met een slechte internetverbinding de prestaties optimaal zijn voor het gebruik van de app.
## 3. Bruikbaarheid (Usability)
Bruikbaarheid is een van de belangrijkste punten naar onze mening. Dit gaat hand in hand met de prestaties van de app omdat goede prestatie de bruikbaarheid van de app sterk verbeteren.

### Plaatsing van knoppen
We hebben goed nagedacht over de plaatsing van de benodigde knoppen en bijbehorende functionaliteiten in een opzicht waarbij we de logica die al bekend is door willen voeren in onze app. Als voorbeeld maken we gebruik van een goed bereikbare tankbeurt-toevoeg knop in de vorm van een + symbool rechts onderin het scherm. Dit is aan de hand van onderzoek de meest logische plek voor een dergelijke progressieve functionaliteit. Hiernaast hebben we gekozen om de uitlog knop, een de-progressieve functionaliteit, links bovenin te plaatsen. Naast de uitlog knop in de hoofdschermen van de app is waar nodig een terug knop geplaatst op de locatie van de uitlog knop op schermen die bereikbaar zijn vanaf de hoofdschermen. 

### Logica in tonen van data
We hebben nagedacht over de logica van het tonen van de ingevoerde en berekende data. Het moet in een volgorde zijn wat logisch is voor de gebruiker. Hierin hebben we de keuze gemaakt om bijvoorbeeld eerst de enkele tankbeurten te tonen, waarna je door middel van tabjes door kunt klikken om de maandelijkse en jaarlijkse data te kunnen zien. Hiernaast hebben we besloten, zoals hierboven bij prestaties beschreven, het toevoegen van tankbeurten makkelijk te maken door middel het aantal verplichte gegevens te limiteren to alleen de initieel benodigde data waarmee de gebruiker later de tankbeurt aan kan passen.

### Gebruik van de fingerprint scanner
We hebben ervoor gekozen om gebruik te maken van de fingerprint scanner voor het inloggen in de applicatie. Dit is goed voor de gebruiksvriendelijkheid voor mensen die een fingerprint scanner hebben omdat dit betekend dat ze heel snel in kunnen loggen zonder hun gegevens in te hoeven voeren.
# 4. Design patterns: Keuzes en onderbouwing
Voor zowel de Android App als de Webservice hebben we een design pattern, of te wel ontwerpprincipes gekozen dat aansloot op het doel van onze applicatie. Ontwerpprincipes zijn universele standaarden gezet voor het programmeren van OO code. Deze principes zijn bewezen de beste manier voor het ontwikkelen van OO code, hiermee is de code ook gelijk in een universele manier geschreven waardoor de code makkelijk te begrijpen is door andere programmeurs.

## Android App: MVVM - Model View Viewmodel
Voor de Android App hebben we gekozen voor het ontwerpprincipe MVVM. MVVM staat voor Model View Viewmodel. Binnen dit ontwerpprincipe werkt de applicatie als volgt:

### Model
De Model is voor het ontvangen en verwerken van de data op de manier zoals de data ontvangen wordt vanuit bijv de database. 


### View
De View is voor het tonen van de data. Dit is zoals we in andere taal de frontend noemen. Dit is wat de gebruiker te zien krijgt.

### Viewmodel
De Viewmodel is voor het verwerken van de data zodat deze op de juiste manier getoond kan worden op de view.

### Onderbouwing
De keuze voor MVVM was snel gemaakt. Een ander ontwerpprincipe wat we gekozen hebben voor de webservice is MVC. MVVM en MVC zijn ontwerpprincipe die op een gelijkwaardige manier werken. Dit zijn beide fijne ontwerpprincipe voor het ontwikkelen van OO code. MVVM sluit aan op onze Android App omdat het van belang is de data op een gescheiden manier te verwerken. Dit heeft ook te maken met veiligheid. Doordat de data binnenkomt in classes die niet direct in verbinding staat met de frontend (view) is het voor bijvoorbeeld hackers lastiger om bij de data te komen. 
Ook zorgt het er voor dat OO programmeren op de juiste manier makkelijker gemaakt word.

## Webservice: MVC - Model View Controller
Voor de webservice hebben we gekozen voor het ontwerpprincipe MVC. MVC staat voor Model View Controller. 

### Model
De Model is voor het ontvangen en verwerken van de data op de manier zoals de data ontvangen wordt vanuit bijv de database. Deze staat enkel in verbinding met de controller.

### View
De View is voor het tonen van de data. Dit is zoals we in andere taal de frontend noemen. Dit is wat de gebruiker te zien krijgt. Deze staat enkel in verbinding met de controller

### Controller
De controller is voor het verwerken van de data zodat deze op de juiste manier getoond kan worden op de view. Dit is de enige class die in verbinding staat met zowel de view als de model.

### Onderbouwing
Voor de webservice hebben we gekozen om het Symfony4 framework te gebruiken. Dit is voor ons beide een bekend framework. Zeker Symfony4 is een fijn en efficiënt framework om te gebruiken omdat je nu zelf kiest welke modules je wilt gebruiken en welke niet. MVC is een van de meest gekozen design patterns, zeker voor webapplicaties. Het bewijst dan ook dat dit een van de beste design patterns is voor het schrijven van OO code. Mede hierom hebben wij voor dit design pattern gekozen, omdat wij hier beide veel mee gewerkt hebben en het bewijst een efficiënt design pattern te zijn.
# 5. Installeren en gebruiken GassApp
Op het moment is het installeren van de app alleen mogelijk door een telefoon met de computer te verbinden en de app naar de mobiele telefoon toe te bouwen. Het doel is uiteraard om de app uit te brengen in de Google play store zodat iedereen de app zou kunnen downloaden en installeren. Om een android app te kunnen installeren heb je een APK nodig. Deze kan gebouwd worden met behulp van Gradle. Dit kun je makkelijk doen in Android studio. Anders dan in de Apple appstore hoeft de app niet geverifieerd te worden en kost het geen geld om de app uit te brengen.
# 6. Highlights en Lowlights
Sommige taken gingen goed en sommige taken gingen wat minder. We beginnen met de highlights.

## Highlights
De webservice was iets wat we al hadden gedaan in onze vorige opleidingen of op onswerk. De keuze maken hoe we dit wilde doen was dus simpel. We hebben voor Symfony4 gekozen omdat we hier beide ervaring mee hebben. Dit is dus een van de dingen die goed ging.

Voor onze eerste Android app zijn wij ook erg tevreden over hoe we mvvm hebben toepassen in de applicatie.

## Lowlights
Het ontwikkelen voor Android was voor ons beide iets wat nieuw was. Dit was uiteraard de bedoeling maar hierdoor liepen we af en toe tegen kleine problemen aan waarbij we niet wisten hoe we bepaalde dingen moesten doen. Dit zorgde af en toe voor een beetje frustratie maar door genoeg onderzoek te doen op het internet kwamen we er wel weer uit. Ook zijn we tijdens het process opnieuw begonnen omdat we niet tevreden waren hoe we mvvm gingen toepassen