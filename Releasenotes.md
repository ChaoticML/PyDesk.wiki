Welkom op de Releasenotes-pagina van HESK Lite! Hier vindt u een overzicht van alle belangrijke updates, nieuwe functionaliteiten en verbeteringen die aan de applicatie zijn toegevoegd.



### Versie 2.0.0 - Eerste Officiële Stabiele Release ✨

Deze release markeert een **significante mijlpaal** en de overgang naar de **eerste officiële stabiele versie** van HESK Lite. Voortbouwend op de robuuste basis van de vorige beta, introduceren we krachtige nieuwe tools voor ticketbeheer, workflowversnelling en een aanzienlijk verbeterde gebruikerservaring. De focus ligt op het efficiënter en overzichtelijker maken van de dagelijkse helpdeskwerkzaamheden, met een sterke nadruk op beveiliging en betrouwbaarheid.

#### Nieuwe Functionaliteiten & Verbeteringen

*   **🔍 Geavanceerd Zoeken, Filteren & Sorteren:** De ticketlijsten hebben nu een uitgebreid controlepaneel. U kunt tickets doorzoeken op trefwoord, filteren op 'Mijn tickets' of 'Niet-toegewezen', en sorteren op aanmaakdatum, prioriteit of status.
*   **🎨 Visuele Indicatoren voor Prioriteit:** Tickets tonen nu een gekleurde rand die de prioriteit aangeeft (Rood = Hoog, Oranje = Gemiddeld, Groen = Laag), zodat u in één oogopslag de meest urgente zaken kunt identificeren.
*   **📅 Datum in Lijstweergave:** De aanmaakdatum van elk ticket is nu direct zichtbaar in de ticketlijsten voor een sneller overzicht.

#### Workflow Versnellers

*   **📝 Sjablonen (Canned Responses):** Via de nieuwe "Sjablonen"-pagina kunt u nu voorgedefinieerde antwoorden aanmaken. Deze kunt u met één klik selecteren en invoegen in een ticketreactie, wat zorgt voor snellere en consistentere communicatie.
*   **🔗 Kennisbank-integratie:** U kunt een ticket nu direct koppelen aan een relevant artikel in de Kennisbank. Een duidelijke link naar de oplossing verschijnt bovenaan de ticketdetails.

#### Betrouwbaarheid & Gebruikerservaring

*   **🔐 Beveiligde Authenticatie (Grote Verbetering):** Het gehele authenticatiesysteem is gerefactord van een onveilige URL-parameter gebaseerde methode naar een robuust, sessie-gebaseerd systeem. Dit omvat wachtwoord-hashing (Scrypt/PBKDF2) en elimineert het risico van het blootstellen van inloggegevens in URL's, wat de algehele beveiliging en gebruikerservaring aanzienlijk verbetert.
*   **📜 Gedetailleerde Geschiedenis (Audit Trail):** De geschiedenis van een ticket is aanzienlijk uitgebreid. Naast reacties worden nu ook alle belangrijke gebeurtenissen automatisch gelogd (aanmaak, statuswijziging, toewijzing, KB-koppeling), wat zorgt voor een complete en transparante tijdlijn.
*   **💬 Verbeterde Meldingen:** De feedback-meldingen (bijv. "Ticket succesvol aangemaakt!") hebben een nieuw, moderner ontwerp en kunnen nu handmatig worden gesloten met een "×"-knop.
*   **🔧 Consistente Datum/Tijd Formattering:** Alle datums en tijdstempels in de applicatie worden nu weergegeven in een consistent en beter leesbaar `DD-MM-YYYY HH:MM` formaat.


### Versie 1.0.0-beta: Eerste Beta Versie

De allereerste publieke beta-versie van de HESK Lite applicatie. Deze release bevat alle kernfunctionaliteiten die de basis vormen van het project.

#### Kernfunctionaliteiten

*   **Ticket Management:** Volledige levenscyclus van tickets (aanmaken, bekijken, toewijzen, status wijzigen).
*   **Kennisbank:** Een geïntegreerde Kennisbank voor het documenteren van oplossingen.
*   **Rapportage:** Een dashboard met visuele grafieken voor statistieken.
*   **Beveiliging:** Sterke AES-encryptie voor vertrouwelijke notities, beveiligd met een hoofdwachtwoord.
*   **Portabiliteit:** De applicatie draait als één enkel `.exe`-bestand zonder installatie.
*   **Automatisering:** Inclusief automatisch printen van nieuwe tickets en een "Afsluiten"-knop in de interface.
*   **Geautomatiseerde Releases:** Een GitHub Action die automatisch een officiële release bouwt en publiceert bij het aanmaken van een nieuwe versie-tag.
