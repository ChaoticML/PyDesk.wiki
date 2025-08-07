# Roadmap PyDesk - Geoptimaliseerde Versie

Dit document schetst de toekomstige richting en geplande ontwikkelingen voor **PyDesk**, met focus op verbeterde veiligheid, prestaties en onderhoudbaarheid. De roadmap is een dynamisch document dat kan worden aangepast op basis van feedback en prioriteiten.

---

## Korte Termijn (Focus: Veiligheid & Stabiliteit)

### 1. **Verbeterde Sessiebeveiliging**
- **Beschrijving:** Verwijder het hoofdwachtwoord uit de sessie en gebruik alleen wachtwoordhashes voor authenticatie.
- **Waarom:** Verhoogt veiligheid door gevoelige informatie niet langer in de sessie op te slaan.
- **Prioriteit:** Hoog

### 2. **Geïntegreerde Logging naar Bestand**
- **Beschrijving:** Implementeer centrale logging die alle applicatieactiviteiten logt naar een bestand (bijv. `logs/app.log`).
- **Waarom:** Verbeterd debugging en audittrail voor productieomgevingen.
- **Prioriteit:** Hoog

### 3. **Verbeterde Foutafhandeling in Database**
- **Beschrijving:** Log alle databasefouten met details in plaats van `try...except pass`.
- **Waarom:** Verbeterd foutopsporing en betrouwbaarheid.
- **Prioriteit:** Hoog

### 4. **Caching voor Rapportages**
- **Beschrijving:** Implementeer eenvoudige cache mechanisme voor grafieken om prestaties te verbeteren.
- **Waarom:** Vermindert CPU-belasting bij herhaalde rapportageaanvragen.
- **Prioriteit:** Middel

---

## Middellange Termijn (Focus: Functionele Uitbreiding & Testbaarheid)

### 5. **Testbare Codestructuur**
- **Beschrijving:** Refactor code om unit tests mogelijk te maken zonder volledige Flask-applicatie.
- **Waarom:** Verhoogt kwaliteit en betrouwbaarheid van toekomstige uitbreidingen.
- **Prioriteit:** Middel

### 6. **Configuratie via Environment Variabelen**
- **Beschrijving:** Maak configuraties (zoals `ENCRYPTION_SALT`) beschikbaar via environment variabelen of een apart bestand.
- **Waarom:** Verbeterde beveiliging en flexibiliteit bij distributie.
- **Prioriteit:** Middel

### 7. **Meertaligheid (Basisimplementatie)**
- **Beschrijving:** Voeg basisondersteuning voor meerdere talen toe met een eenvoudige taalwisselaar.
- **Waarom:** Maakt de applicatie toegankelijker voor bredere gebruikersgroepen.
- **Prioriteit:** Laag

---

## Lange Termijn (Focus: Uitgebreide Mogelijkheden & Performance)

### 8. **Geavanceerde Gebruikersbeheer**
- **Beschrijving:** Implementatie van rolbeheer met admin/agent rollen.
- **Waarom:** Voorbereiding op grotere organisaties en meer complexe gebruiksscenario's.
- **Prioriteit:** Laag

### 9. **Theming & Customisatie**
- **Beschrijving:** Beperkte thema-opties zoals donkere modus of accentkleuren.
- **Waarom:** Verbeterde gebruikerservaring en aanpasbaarheid.
- **Prioriteit:** Laag

---

## Implementatietijdlijn (Geschat)

| Periode | Taken |
|--------|-------|
| 1-2 weken | Sessiebeveiliging, logging naar bestand, foutafhandeling |
| 3-4 weken | Caching voor rapportages, testbaarheid verbeteren |
| 5-6 weken | Configuratie via environment variabelen |
| 7+ weken | Meertaligheid en rolbeheer (optioneel) |