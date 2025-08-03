# Architectuur Overzicht

Dit document biedt een dieper inzicht in de interne structuur en het ontwerp van **PyDesk**. De architectuur is specifiek gekozen om te voldoen aan de kernprincipes van het project: lichtgewicht, volledig op zichzelf staand (standalone), veilig en gebruiksvriendelijk.

### Kernprincipes van het Ontwerp

Voordat we de individuele componenten induiken, is het belangrijk te begrijpen hoe de architectuur de algemene doelen van **PyDesk** ondersteunt:

*   **Lichtgewicht & Snel:** Minimaliseer overhead en resourcegebruik, zowel in de code als tijdens runtime.
*   **Standalone & Draagbaar:** Vereist geen externe installaties of complexe configuraties; alles zit in één distributiebestand.
*   **Veilig:** Gegevensbeveiliging en bescherming van gevoelige informatie staan centraal.
*   **Modulair & Onderhoudbaar:** De codebasis moet gemakkelijk te begrijpen, uit te breiden en te onderhouden zijn.

### Componenten van de Architectuur

**PyDesk** is opgebouwd uit verschillende, goed gedefinieerde componenten die samenwerken om de helpdeskfunctionaliteit te leveren:

### 1. Python & Flask Backend

De ruggengraat van **PyDesk** is geschreven in Python 3.11 en maakt gebruik van het Flask webframework.

*   **Flask Webframework:** Gekozen vanwege zijn lichtgewicht en "microframework" aard. Flask biedt de flexibiliteit om precies die functionaliteit te implementeren die nodig is, zonder onnodige overhead.
*   **Waitress WSGI Server:** De applicatie wordt niet gedraaid met de ingebouwde ontwikkelserver van Flask, maar met `waitress`, een productie-grade, pure-Python WSGI-server. Dit zorgt voor een stabielere, efficiëntere en veiligere runtime-omgeving.
*   **Application Factory Patroon (`app/__init__.py`):** De applicatie wordt geïnitialiseerd via de `create_app()` functie. Dit patroon verbetert de testbaarheid, maakt configuratiebeheer eenvoudiger en ondersteunt flexibele applicatie-instanties.
*   **Blueprints (`app/routes_*.py`, `app/auth.py`):** De applicatielogica is onderverdeeld in logische modules (Blueprints): `main`, `kb`, `templates`, `reports` en `auth`. Deze scheiding bevordert modulariteit en een heldere organisatie.

### 2. SQLite Database

Voor data-opslag gebruikt **PyDesk** SQLite, een serverloze, zelfstandige en file-gebaseerde database.

*   **`app/database.py`:** Deze module beheert alle interacties met de SQLite-database en definieert het schema.
*   **`tickets.db`:** Alle applicatiegegevens worden opgeslagen in één enkel `.db`-bestand binnen de `data/` map, wat bijdraagt aan de draagbare aard van **PyDesk**.
*   **Geïndexeerde Tabellen:** Belangrijke kolommen zijn geïndexeerd om snelle zoek-, filter- en sorteerbewerkingen te garanderen.
*   **Geparameteriseerde Queries:** Alle database-interacties maken gebruik van geparameteriseerde queries om SQL-injectieaanvallen te voorkomen.

### 3. Frontend (Jinja2, HTML, CSS)

De gebruikersinterface van **PyDesk** wordt gerenderd met standaard webtechnologieën, waaronder de Jinja2 templating engine, voor een dynamische en schone UI.

### 4. Beveiliging & Utilities

Essentiële functionaliteiten en beveiligingsaspecten worden beheerd in aparte modules:

*   **`app/auth.py`:** Beheert het gehele authenticatieproces, inclusief wachtwoord-hashing (`scrypt`), veilig sessiebeheer en de `@login_required` decorator.
*   **`app/utils.py`:** Bevat diverse helpfuncties, zoals sterke AES-encryptie (Fernet) voor vertrouwelijke notities en dynamische grafiekgeneratie met Matplotlib.
*   **`app/printer.py`:** Verantwoordelijk voor het genereren van printbare ticketinformatie zonder gevoelige data.

### 5. Applicatiebundeling & Distributie

*   **`run.py`:** Het startpunt van de applicatie.
*   **PyInstaller:** Deze tool bundelt de hele Python-applicatie in één enkel uitvoerbaar `.exe`-bestand voor Windows, wat het "zero-install" principe van **PyDesk** realiseert.
*   **GitHub Actions (CI/CD):** Een geautomatiseerde pipeline stroomlijnt het bouw- en distributieproces voor nieuwe releases.

### Hoe Componenten Samenwerken

De architectuur volgt een typisch webapplicatiemodel:
1.  Een gebruiker opent de `.exe`, die de `waitress` server start om de Flask-applicatie te hosten en automatisch een webbrowser opent.
2.  Na succesvolle authenticatie wordt een veilige sessie opgezet.
3.  Gebruikersinteracties leiden tot HTTP-requests die door de Flask-routes worden afgehandeld.
4.  Deze routes interacteren met de database om gegevens te beheren.
5.  Voor specifieke taken worden de utiliteitsmodules aangesproken.
6.  De resultaten worden teruggestuurd naar de browser als dynamisch gerenderde HTML-pagina's.
7.  Alle belangrijke acties worden gelogd via de audit trail functionaliteit.

Deze architectuur zorgt voor een robuuste, veilige en efficiënte helpdesk-applicatie die voldoet aan de eisen van een lichtgewicht, draagbaar systeem.

---