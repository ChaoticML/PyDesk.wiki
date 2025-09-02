### **Architectuur Overzicht**

Dit document biedt een dieper inzicht in de interne structuur en het ontwerp van **PyDesk**. De architectuur is specifiek gekozen om te voldoen aan de kernprincipes van het project: een lichtgewicht, volledig op zichzelf staande, veilige en onderhoudbare applicatie.

#### **Gouden Regel van het Ontwerp**

Voordat we de individuele componenten induiken, is het essentieel om de "Gouden Regel" te begrijpen die elke architecturale beslissing heeft beïnvloed:

> **Simpliciteit en betrouwbaarheid voor een lokale, single-user context winnen altijd van schaalbaarheid voor een multi-user, web-schaal context.**

Deze regel verklaart waarom we kiezen voor SQLite in plaats van PostgreSQL, directe queries in plaats van een ORM, en een eenvoudige, robuuste bundel in plaats van een complexe webdeployment.

### **Componenten van de Architectuur**

**PyDesk** is opgebouwd uit verschillende, goed gedefinieerde componenten die samenwerken om de helpdeskfunctionaliteit te leveren.

#### **1. Backend (Python 3.11 & Flask)**

De ruggengraat van **PyDesk** is geschreven in Python en maakt gebruik van het Flask webframework.

*   **Flask Webframework:** Gekozen vanwege zijn lichtgewicht en "microframework" aard. Flask biedt de flexibiliteit om precies de benodigde functionaliteit te implementeren zonder onnodige overhead.
*   **Waitress WSGI Server:** In plaats van de ingebouwde ontwikkelserver van Flask, wordt `waitress` gebruikt. Dit is een productie-grade, pure-Python WSGI-server die zorgt voor een stabielere, efficiëntere en veiligere runtime-omgeving, zelfs in een lokale context.
*   **Application Factory Patroon (`app/__init__.py`):** De applicatie wordt geïnitialiseerd via de `create_app()` functie. Dit patroon verbetert de testbaarheid, maakt configuratiebeheer centraal en voorkomt circulaire imports.
*   **Blueprints (`app/routes_*.py`, `app/auth.py`):** De applicatielogica is opgedeeld in logische modules (Blueprints) zoals `main`, `kb`, `reports` en `auth`. Deze scheiding bevordert modulariteit, een heldere organisatie van routes en maakt de codebase schaalbaar qua features.

#### **2. Dataopslag (SQLite)**

Voor dataopslag gebruikt **PyDesk** SQLite, een serverloze, zelfstandige en bestandsgebaseerde database, perfect passend bij de standalone filosofie.

*   **Centrale Datamodule (`app/database.py`):** Deze module fungeert als de *enige* interface met de database. Het definieert het schema en bevat alle CRUD-operaties (Create, Read, Update, Delete). Dit centraliseert de datalogica en maakt het onderhoud eenvoudiger.
*   **Draagbaar Databasebestand:** Alle applicatiegegevens worden opgeslagen in één enkel `.db`-bestand binnen de `data/` map, wat de draagbaarheid van de applicatie versterkt.
*   **Geen ORM (Object-Relational Mapper):** Een bewuste keuze om een ORM (zoals SQLAlchemy) te vermijden. Door directe, geparameteriseerde SQL-queries te gebruiken, behouden we volledige controle over de database-interacties, vermijden we een zware afhankelijkheid en houden we de applicatie lichtgewicht.
*   **Geparameteriseerde Queries:** Alle database-interacties maken gebruik van "placeholder" queries (bijv. `SELECT * FROM tickets WHERE id = ?`) om SQL-injectieaanvallen te voorkomen.

#### **3. Frontend (Jinja2 & Standaard Webtechnologieën)**

De gebruikersinterface wordt gerenderd met de Jinja2 templating engine, die naadloos integreert met Flask.

*   **Templates (`app/templates/`):** De structuur van de webpagina's is gedefinieerd in HTML-bestanden met Jinja2-syntax voor dynamische content.
*   **Styling & Scripts (`app/static/`):** Alle CSS en eventuele JavaScript-bestanden staan in de `static` map, gescheiden van de applicatielogica.

#### **4. Beveiliging & Utilities**

Essentiële functionaliteiten en beveiligingsaspecten worden beheerd in aparte, gespecialiseerde modules.

*   **Authenticatie (`app/auth.py`):** Beheert het gehele authenticatieproces, inclusief het hashen en verifiëren van wachtwoorden (met `scrypt` via Werkzeug), veilig sessiebeheer en de `@login_required` decorator om routes te beveiligen.
*   **Utilities (`app/utils.py`):** Bevat diverse helpfuncties, zoals:
    *   **Encryptie:** Sterke AES-encryptie (via Fernet) voor het versleutelen van vertrouwelijke notities.
    *   **Grafiekgeneratie:** Dynamische grafieken met Matplotlib voor de rapportagepagina.
*   **Printer (`app/printer.py`):** Verantwoordelijk voor het genereren van printbare ticketinformatie, waarbij gevoelige data bewust wordt weggelaten.

#### **5. Applicatiebundeling & Distributie**

Het doel is een "zero-install" ervaring voor de eindgebruiker.

*   **Entry Point (`run.py`):** Het startpunt van de applicatie, dat de `create_app` factory aanroept, de `waitress` server configureert en de webbrowser opent.
*   **PyInstaller & `.spec`-bestand:** Deze tool bundelt de volledige Python-applicatie, inclusief alle afhankelijkheden, in één enkel uitvoerbaar `.exe`-bestand voor Windows. De complexiteit van de bundel wordt beheerd in een `run.spec`-bestand voor een betrouwbare en reproduceerbare build.
*   **CI/CD (GitHub Actions):** Een geautomatiseerde pipeline stroomlijnt het bouw- en distributieproces. Bij elke push naar de `main` branch wordt een nieuwe development-build gemaakt, wat zorgt voor continue integratie en snelle feedback.

---

### **Hoe de Componenten Samenwerken: Een Gebruikersverzoek**

1.  **Start:** De gebruiker dubbelklikt op `PyDesk.exe`. `run.py` wordt uitgevoerd.
2.  **Server & Browser:** De `waitress` server start de Flask-applicatie op een lokale poort. Een browser-venster wordt automatisch geopend naar de applicatie-URL.
3.  **Request:** De gebruiker navigeert (bijv. naar de ticketlijst). De browser stuurt een HTTP GET-request naar de server.
4.  **Routing:** Flask ontvangt het request en koppelt de URL aan de juiste route-functie in een van de Blueprint-bestanden (bijv. `index()` in `routes_main.py`).
5.  **Authenticatie:** De `@login_required` decorator in `auth.py` controleert of er een geldige gebruikerssessie is.
6.  **Datalogica:** De route-functie roept een functie aan in `database.py` (bijv. `get_active_tickets()`).
7.  **Database Query:** `database.py` voert een veilige, geparameteriseerde SQL-query uit op het SQLite-bestand.
8.  **Dataverwerking:** De route-functie ontvangt de data terug van de database.
9.  **Rendering:** De data wordt doorgegeven aan een Jinja2-template (`index.html`).
10. **Response:** Flask/Jinja2 renderen de template naar pure HTML.
11. **Weergave:** De gegenereerde HTML wordt teruggestuurd naar de browser en aan de gebruiker getoond.

Deze architectuur zorgt voor een robuuste, veilige en efficiënte helpdesk-applicatie die perfect voldoet aan de eisen van een lichtgewicht, draagbaar systeem.