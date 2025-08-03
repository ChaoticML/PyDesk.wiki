Dit document biedt een dieper inzicht in de interne structuur en het ontwerp van HESK Lite. De architectuur is specifiek gekozen om te voldoen aan de kernprincipes van het project: lichtgewicht, volledig op zichzelf staand (standalone), veilig en gebruiksvriendelijk.
Kernprincipes van het Ontwerp
Voordat we de individuele componenten induiken, is het belangrijk te begrijpen hoe de architectuur de algemene doelen van HESK Lite ondersteunt:
##### Lichtgewicht & Snel: Minimaliseer overhead en resourcegebruik, zowel in de code als tijdens runtime.
##### Standalone & Draagbaar: Vereist geen externe installaties of complexe configuraties; alles zit in één distributiebestand.
##### Veilig: Gegevensbeveiliging en bescherming van gevoelige informatie staan centraal.
##### Modulair & Onderhoudbaar: De codebasis moet gemakkelijk te begrijpen, uit te breiden en te onderhouden zijn.
Componenten van de Architectuur
HESK Lite is opgebouwd uit verschillende, goed gedefinieerde componenten die samenwerken om de helpdeskfunctionaliteit te leveren:
## 1. Python & Flask Backend
De ruggengraat van HESK Lite is geschreven in Python 3.11 en maakt gebruik van het Flask webframework.
Flask Webframework: Gekozen vanwege zijn lichtgewicht en "microframework" aard. Flask biedt de flexibiliteit om precies die functionaliteit te implementeren die nodig is, zonder onnodige overhead.
Waitress WSGI Server: De applicatie wordt niet gedraaid met de ingebouwde ontwikkelserver van Flask, maar met waitress, een productie-grade, pure-Python WSGI-server. Dit zorgt voor een stabielere, efficiëntere en veiligere runtime-omgeving.
Application Factory Patroon (app/__init__.py): De applicatie wordt geïnitialiseerd via de create_app() functie. Dit patroon verbetert de testbaarheid, maakt configuratiebeheer eenvoudiger en ondersteunt flexibele applicatie-instanties.
Blueprints (app/routes_*.py, app/auth.py): De applicatielogica is onderverdeeld in logische modules (Blueprints):
main: Hoofdfunctionaliteit voor ticketoverzicht, aanmaak, weergave en basisacties.
kb: Beheer van kennisbankartikelen.
templates: Beheer van voorgedefinieerde antwoordsjablonen.
reports: Genereren van visuele rapportages.
auth: Veilige authenticatie en sessiebeheer.
Deze scheiding bevordert modulariteit en een heldere organisatie van de routes en view-functies.
## 2. SQLite Database
Voor data-opslag gebruikt HESK Lite SQLite, een serverloze, zelfstandige en file-gebaseerde database.
app/database.py: Deze module beheert alle interacties met de SQLite-database. Het definieert het databaseschema (init_db()), inclusief tabellen voor tickets, opmerkingen, kennisbankartikelen en sjablonen.
tickets.db: Alle applicatiegegevens worden opgeslagen in één enkel .db-bestand binnen de data/ map van de applicatie. Dit draagt bij aan de standalone en draagbare aard van HESK Lite.
Geïndexeerde Tabellen: Belangrijke kolommen zijn geïndexeerd om snelle zoek-, filter- en sorteerbewerkingen te garanderen, zelfs met een groeiend aantal tickets.
Geparameteriseerde Queries: Alle database-interacties maken gebruik van geparameteriseerde queries om SQL-injectieaanvallen te voorkomen, wat essentieel is voor de beveiliging.
## 3. Frontend (Jinja2, HTML, CSS)
De gebruikersinterface van HESK Lite wordt gerenderd met standaard webtechnologieën:
Jinja2 Templating Engine: Geïntegreerd met Flask, maakt Jinja2 het mogelijk om dynamisch HTML-pagina's te genereren op basis van de data uit de backend.
HTML & CSS: De structuur van de pagina's wordt gedefinieerd in HTML-bestanden (app/templates/), en de visuele stijl wordt verzorgd door een enkel CSS-bestand (app/static/css/style.css), wat zorgt voor een consistente en schone gebruikersinterface.
## 4. Beveiliging & Utilities
Essentiële functionaliteiten en beveiligingsaspecten worden beheerd in aparte utiliteitsmodules:
app/auth.py: Beheert het gehele authenticatieproces. Dit omvat:
Wachtwoord-hashing: Maakt gebruik van Werkzeug.security (die scrypt of pbkdf2 implementeert) om wachtwoorden veilig te hashen en op te slaan.
Sessiebeheer: Gebruikt Flask-sessies om een veilige, staatvolle verbinding te onderhouden na de initiële login, waardoor het doorgeven van inloggegevens in URL's wordt voorkomen.
@login_required Decorator: Beveiligt alle applicatieroutes, zodat alleen geauthenticeerde gebruikers toegang hebben.
app/utils.py: Bevat diverse helpfuncties, waaronder:
Cryptografie: Gebruikt de cryptography bibliotheek (Fernet) voor sterke AES-encryptie van vertrouwelijke notities, beveiligd door het hoofdwachtwoord van de applicatie.
Grafiek Generatie: Maakt gebruik van Matplotlib om dynamisch visuele rapporten te genereren als PNG-afbeeldingen, die direct door de browser kunnen worden weergegeven.
Datum/Tijd Formattering: Zorgt voor consistente weergave van datums en tijden in de hele applicatie.
app/printer.py: Verantwoordelijk voor het genereren van printbare ticketinformatie en het aansturen van de standaardprinter van het besturingssysteem. Dit gebeurt zonder gevoelige informatie te printen.
## 5. Applicatiebundeling & Distributie
run.py: Het startpunt van de Flask-applicatie.
PyInstaller: Deze tool wordt gebruikt om de hele Python-applicatie, inclusief de Python-runtime en alle afhankelijkheden, te bundelen in één enkel uitvoerbaar .exe-bestand voor Windows. Dit realiseert het "zero-install" en "standalone" principe van HESK Lite.
GitHub Actions (CI/CD): Een geautomatiseerde pipeline zorgt ervoor dat nieuwe versies van de applicatie betrouwbaar worden gebouwd en gedistribueerd, wat het releaseproces stroomlijnt.
## 6. Hoe Componenten Samenwerken
De architectuur volgt een typisch webapplicatiemodel:
Een gebruiker opent de .exe, die de waitress server start om de Flask-applicatie te hosten, en vervolgens automatisch een webbrowser opent naar de inlogpagina.
Na succesvolle authenticatie (via app/auth.py), wordt een veilige sessie opgezet.
Gebruikersinteracties in de browser leiden tot HTTP-requests die door de Flask-routes (app/routes_*.py) worden afgehandeld.
Deze routes interacteren met de database (app/database.py) om gegevens op te halen, op te slaan of bij te werken.
Voor specifieke taken (bijv. encryptie, grafieken genereren), roepen de routes functies aan in app/utils.py.
De resultaten worden verwerkt en teruggestuurd naar de browser als dynamisch gerenderde HTML-pagina's (app/templates/) of afbeeldingen.
Alle belangrijke acties worden gelogd in de database via de audit trail functionaliteit.
Deze architectuur zorgt voor een robuuste, veilige en efficiënte helpdesk-applicatie die voldoet aan de eisen van een lichtgewicht, draagbaar systeem.
