# Roadmap PyDesk

Dit document schetst de toekomstige richting en geplande ontwikkelingen voor PyDesk. De roadmap is een dynamisch document en kan worden aangepast op basis van feedback, nieuwe inzichten en prioriteiten. We streven ernaar de kernprincipes van lichtgewicht, gebruiksgemak en veiligheid te allen tijde te handhaven.

---

### Korte Termijn (Focus: Verfijning, Robuustheid & Directe Bruikbaarheid)

*   **Wachtwoord Wijzigen Functionaliteit:** Een veilige manier voor de gebruiker om het hoofdwachtwoord te wijzigen vanuit de applicatie-interface. Dit omvat het opnieuw versleutelen van alle gevoelige notities met de nieuwe sleutel.
*   **Asynchrone Printfunctionaliteit:** De printopdracht verplaatsen naar een aparte thread, zodat de gebruikersinterface direct reageert en niet hoeft te wachten op de printer.
*   **Verbeterde Foutafhandeling & Logging:** De `try-except` blokken in de database-laag uitbreiden met gedetailleerde logging om foutopsporing te vergemakkelijken.
*   **Verdedigende Code (Input Limieten):** Een eenvoudige controle toevoegen op de lengte van grote tekstvelden (zoals 'beschrijving') om extreem grote invoer te voorkomen en een waarschuwing te loggen.

### Middellange Termijn (Focus: Functionele Uitbreiding & Prestaties)

*   **Paginatie voor Ticketlijsten:** Implementeer paginering op de "Actieve Tickets" en "Archief" pagina's om de laadtijd en het geheugengebruik drastisch te verminderen wanneer er duizenden tickets in de database staan.
*   **Rich Text Editor (WYSIWYG):** Implementatie van een eenvoudige Rich Text Editor voor ticketbeschrijvingen, reacties en kennisbankartikelen.
*   **Bijlage Ondersteuning (Lokaal):** De mogelijkheid om een beperkt aantal bestanden (bijv. screenshots) toe te voegen aan tickets.
*   **Data Export (Basis & Geavanceerd):** Een functie om tickets te exporteren naar `.txt` (enkel) en `CSV` (lijsten).
*   **Performance Tuning (Caching & Indexing):**
    *   Implementeer `functools.lru_cache` op functies die vaak dezelfde, niet-veranderende data ophalen (zoals de lijst met sjablonen).
    *   Analyseer veelvoorkomende queries en voeg gecombineerde database-indexen toe (bijv. op `(assigned_to, status)`) om de filterprestaties te versnellen.

### Lange Termijn (Focus: Uitgebreide Mogelijkheden)

*   **Meerdere Gebruikers & Rolbeheer (Optioneel):** Onderzoek naar de implementatie van een robuuster gebruikersbeheersysteem.
*   **Theming/Customisatie (Beperkt):** Beperkte opties voor visuele aanpassing, zoals een "donkere modus".

---