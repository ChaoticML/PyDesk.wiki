## Roadmap HESK Lite

Dit document schetst de toekomstige richting en geplande ontwikkelingen voor HESK Lite. De roadmap is een dynamisch document en kan worden aangepast op basis van feedback van gebruikers, nieuwe inzichten en prioriteiten. We streven ernaar de kernprincipes van lichtgewicht, gebruiksgemak en veiligheid te allen tijde te handhaven.

### Korte Termijn (Focus: Verfijning & Directe Bruikbaarheid)

Deze fase richt zich op snelle, impactvolle verbeteringen die de bestaande functionaliteit verfijnen en de gebruikerservaring verder optimaliseren.

*   **Wachtwoord Wijzigen Functionaliteit:** Mogelijkheid voor de ingelogde gebruiker om het hoofdwachtwoord veilig te wijzigen vanuit de applicatie-interface. Dit bouwt voort op de nieuwe veilige authenticatie.
*   **Verbeterde Filteropties voor Audit Trail:** De geschiedenisweergave van tickets doorzoekbaar en filterbaar maken (bijv. op event-type of datum) voor snellere analyse van ticketlevenscycli.
*   **UI/UX Optimalisaties:** Doorlopende kleine verbeteringen aan de gebruikersinterface en -ervaring, inclusief aanpassingen in layout, responsiviteit en visuele feedback om de dagelijkse workflow nog soepeler te maken.

### Middellange Termijn (Focus: Functionele Uitbreiding)

Deze fase omvat de toevoeging van nieuwe functies die de productiviteit en mogelijkheden van HESK Lite aanzienlijk zullen uitbreiden, zonder de applicatie te verzwaren.

*   **Rich Text Editor:** Implementatie van een WYSIWYG (What You See Is What You Get) editor voor ticketbeschrijvingen, commentaren en kennisbankartikelen. Dit maakt rijkere content opmaak mogelijk (bijv. vetgedrukt, lijsten, links).
*   **Bijlage Ondersteuning (Basic):** De mogelijkheid om een beperkt aantal bestanden (bijv. screenshots, documenten) toe te voegen aan tickets. Dit vereist een robuuste, lokale opslagoplossing die compatibel is met het "één bestand" principe.
*   **Eenvoudige Notificaties:** Basis notificatiemogelijkheden, zoals desktopmeldingen bij nieuwe ticketactiviteit of een optionele, eenvoudige e-mailnotificatie voor nieuwe tickets/updates (mits SMTP-configuratie extreem eenvoudig te houden is voor standalone gebruik).
*   **Data Export Functie:** Mogelijkheid om ticket- en/of kennisbankgegevens te exporteren naar gestructureerde formaten (bijv. CSV, PDF) voor externe analyse of back-updoeleinden.

### Lange Termijn (Focus: Uitgebreide Mogelijkheden & Schaalbaarheid)

Deze fase omvat meer significante veranderingen en uitbreidingen die mogelijk een diepergaande impact hebben op de architectuur, maar de applicatie naar een hoger niveau tillen qua functionaliteit.

*   **Meerdere Gebruikers & Rolbeheer:** Implementatie van een robuuster gebruikersbeheersysteem, waardoor meerdere personen met verschillende rollen (bijv. admin, student) de applicatie kunnen gebruiken, elk met hun eigen inlog. Dit vereist een heroverweging van de huidige `config/settings.py`-gebaseerde gebruikersafhandeling.
*   **Geavanceerde Zoekindexering:** Verbetering van de zoekprestaties en -nauwkeurigheid, mogelijk door integratie met een lokaal, lichtgewicht zoekindexeringsoplossing (bijv. Whoosh) voor snellere full-text zoekopdrachten.
*   **Theming/Customisatie (Beperkt):** Beperkte opties voor visuele aanpassing van de gebruikersinterface, om aan te sluiten bij specifieke voorkeuren van de gebruiker.