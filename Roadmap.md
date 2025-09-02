### **Roadmap PyDesk**

Dit document schetst de toekomstige richting voor PyDesk. De roadmap is een dynamisch document en wordt aangepast op basis van feedback en nieuwe inzichten. Elke stap wordt getoetst aan onze kernprincipes: **lichtgewicht, gebruiksgemak en veiligheid voor een lokale context.**

---

### **Korte Termijn (Focus op Robuustheid & Gebruikersgemak)**

Deze doelen verhogen de dagelijkse kwaliteit en betrouwbaarheid van de applicatie.

*   ✅ **Wachtwoord Wijzigen Functionaliteit**
    *   **Wat:** Een veilige interface waarmee de gebruiker het hoofdwachtwoord kan wijzigen.
    *   **Cruciaal:** Dit proces moet alle bestaande versleutelde notities atomair (alles-of-niets) opnieuw versleutelen met de nieuwe sleutel om dataverlies te voorkomen.

*   ✅ **Asynchrone Printfunctionaliteit**
    *   **Wat:** De printopdracht verplaatsen naar een achtergrondthread.
    *   **Waarom:** De gebruikersinterface blijft direct responsief en bevriest niet, zelfs als de printer traag is of problemen heeft.

*   ✅ **Centralisatie Foutafhandeling & Logging**
    *   **Wat:** Implementeren van een centrale decorator of context manager voor database-operaties die `try-except`-blokken standaardiseert en gedetailleerde, contextrijke fouten logt.
    *   **Waarom:** Maakt de code DRY (Don't Repeat Yourself) en verbetert de consistentie van logging, wat toekomstige debugging enorm versnelt.

*   ✅ **Defensieve Invoerlimieten**
    *   **Wat:** Een eenvoudige validatie toevoegen op de lengte van grote tekstvelden (zoals beschrijving/commentaar) in de backend.
    *   **Waarom:** Voorkomt databasefouten of performanceproblemen door onrealistisch grote (al dan niet kwaadwillende) invoer.

---

### **Middellange Termijn (Focus op Schaalbaarheid & Functionaliteit)**

Deze doelen maken PyDesk krachtiger voor gebruikers met een grotere hoeveelheid data, zonder de lichtgewicht aard aan te tasten.

*   🚀 **Paginatie voor Ticketlijsten**
    *   **Wat:** Implementeer server-side paginering op de "Actieve Tickets" en "Archief" pagina's.
    *   **Waarom:** Drastische vermindering van laadtijd en geheugengebruik. Maakt de applicatie bruikbaar, zelfs met duizenden tickets.

*   🚀 **Data Export Functies**
    *   **Wat:** Een functie om data te exporteren.
        *   **Enkel ticket:** Exporteren naar een overzichtelijk `.txt` of `.md` (Markdown) bestand.
        *   **Ticketlijsten:** Exporteren naar `CSV` voor gebruik in spreadsheets.

*   🚀 **Bijlage Ondersteuning (Lokaal)**
    *   **Wat:** De mogelijkheid om een beperkt aantal bestanden (bijv. screenshots) lokaal te koppelen aan tickets.
    *   **Implementatie-idee:** Bestanden opslaan in een `data/attachments` map met een unieke naam en de referentie in de database opslaan. Dit houdt de database zelf klein.

*   🚀 **Performance Tuning (Caching & Indexing)**
    *   **Wat:** Optimaliseren van veelvoorkomende database-operaties.
        *   **Applicatie Caching:** Implementeer `functools.lru_cache` op functies die vaak dezelfde data ophalen (zoals `get_all_templates`).
        *   **Database Indexing:** Analyseer veelgebruikte filter- en sorteeropties en voeg gecombineerde database-indexen toe (bijv. op `(status, assigned_to)`) om queries te versnellen.

---

### **Toekomstvisie & Mogelijke Richtingen**

Deze ideeën zijn groter van opzet en vereisen zorgvuldige overweging om trouw te blijven aan de "Gouden Regel".

*   🎨 **Theming & Customisatie**
    *   **Wat:** Beperkte opties voor visuele aanpassing.
        *   **Donkere Modus:** Een schakelaar in de instellingen voor een donker thema.
        *   **Custom CSS:** Mogelijkheid voor gevorderde gebruikers om een `custom.css` bestand te laden voor persoonlijke aanpassingen.

*   📝 **Rich Text Editor (WYSIWYG)**
    *   **Wat:** Implementatie van een *zeer lichtgewicht*, bij voorkeur dependency-vrije, JavaScript-gebaseerde Rich Text Editor.
    *   **Voorwaarde:** De gekozen editor mag de laadtijd en complexiteit van de applicatie niet significant verhogen.

*   👥 **Meerdere Gebruikers & Rolbeheer**
    *   **Belangrijke Overweging:** Dit is de enige feature die de "single-user" kernfilosofie direct uitdaagt. Implementatie zou een aanzienlijke architecturale wijziging betekenen.
    *   **Mogelijke Aanpak:** Dit zou kunnen worden ontwikkeld als een aparte, optionele "team-modus" of zelfs een aparte branch/versie van PyDesk om de eenvoud van de basisversie te behouden. Vereist grondig onderzoek.