# Testprocedure en Kwaliteitsborging

Om de stabiliteit, prestaties en betrouwbaarheid van **PyDesk** te garanderen, wordt elke belangrijke versie onderworpen aan een realistische, meerdaagse load-test. Dit proces simuleert langdurig gebruik en fungeert als een cruciale kwaliteitscontrole voordat een nieuwe versie wordt vrijgegeven.

De tests worden uitgevoerd in een gecontroleerde virtuele omgeving, gehost op een Dell PowerEdge R630 server, om een representatieve "balie-pc" omgeving na te bootsen.

### Testomgeving

*   **Server Hardware:** Dell PowerEdge R630
*   **Hypervisor:** Proxmox VE
*   **Gast-VM:** Een schone installatie van Windows 10 en 11 Pro, die de doel-werkplek simuleert (bijv. 4 vCPU's, 8GB RAM).
*   **Testmethode:** De `PyDesk.exe` en een op maat gemaakt Python-testscript draaien gelijktijdig op dezelfde VM om een realistische, lokale gebruikssituatie te simuleren.

### Load Test Script

Het doel van het script is niet om de server te overspoelen, maar om het **realistische, dagelijkse gebruik** over een langere periode te simuleren. Het script maakt een configureerbaar aantal tickets aan, netjes verspreid over een werkdag van 8 uur. Dit test zowel de directe prestaties als de stabiliteit op de lange termijn.

**Het testscript (`load_test.py`):**
```python
import requests
import random
import time
import datetime
import logging
from concurrent.futures import ThreadPoolExecutor, as_completed

# ==============================================================================
# PyDesk - Geoptimaliseerd Realistisch Lokaal Load Test Script
# ==============================================================================

# --- Configuratie ---
TARGET_URL = "http://127.0.0.1:5001"
USERNAME = "admin"
PASSWORD = "het-wachtwoord-voor-de-build" # Wachtwoord van de .exe die je test

TICKETS_PER_DAY = 400      # Aantal tickets om per dag aan te maken
WORKDAY_HOURS = 8          # Verspreid de tickets over dit aantal uren
MAX_CONCURRENT_WORKERS = 10 # Hoeveelheid Werkers

# --- Logging Configuratie ---
logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')

# --- Realistische Testdata ---
REQUESTER_NAMES = ["Jan de Vries", "Pieter Janssen", "Marieke de Groot", "Karin van Dijk", "Fatima El Amrani"]
COMMON_ISSUES = [
    "Kan niet inloggen op de portal",
    "Printer 'PRN-02' geeft foutmelding 50.4",
    "Hulp nodig bij installatie van softwarepakket X",
    "Verbinding met de netwerkschijf (H:) is verbroken",
    "Wachtwoord reset nodig voor applicatie Y",
    "Blauw scherm bij opstarten laptop (BSOD)",
    "Outlook synchroniseert mijn e-mails niet meer"
]

class LoadTester:
    """Beheert de sessie en de logica voor het aanmaken van tickets."""

    def __init__(self, target_url, username, password):
        self.target_url = target_url
        self.username = username
        self.password = password
        self.session = requests.Session() # Gebruik een sessie-object voor efficiëntie!

    def login(self):
        """Logt in met het sessie-object. Retourneert True bij succes."""
        try:
            login_url = f"{self.target_url}/auth/login"
            payload = {'username': self.username, 'password': self.password}
            logging.info("Poging tot inloggen...")
            response = self.session.post(login_url, data=payload, allow_redirects=False, timeout=10)

            if response.status_code == 302 and 'session' in self.session.cookies:
                logging.info("✅ Succesvol ingelogd en sessie is opgeslagen.")
                return True
            else:
                logging.error(f"❌ Inloggen mislukt! Status: {response.status_code}, Response: {response.text}")
                return False
        except requests.exceptions.RequestException as e:
            logging.error(f"❌ Fout tijdens inloggen: {e}")
            return False

    def create_ticket(self, ticket_id):
        """Maakt één realistisch ticket aan binnen de bestaande sessie."""
        try:
            create_url = f"{self.target_url}/create"
            ticket_data = {
                'requester_name': random.choice(REQUESTER_NAMES),
                'requester_phone': f'06-{random.randint(10000000, 99999999)}',
                'requester_email': f'test.{random.randint(1, 1000)}@pydesk-test.local',
                'title': f"Ticket #{ticket_id}: {random.choice(COMMON_ISSUES)}",
                'description': f'Dit is een automatisch gegenereerd ticket.\nDetails: {random.choice(COMMON_ISSUES)}.\nTimestamp: {datetime.datetime.now()}',
                'sensitive_notes': '',
                'priority': random.choice(['Laag', 'Gemiddeld', 'Hoog'])
            }
            
            response = self.session.post(create_url, data=ticket_data, timeout=10, allow_redirects=False)

            if response.status_code == 302 and '/ticket/' in response.headers.get('Location', ''):
                return True, f"Ticket {ticket_id} succesvol aangemaakt"
            elif response.status_code == 302 and '/auth/login' in response.headers.get('Location', ''):
                return False, f"Ticket {ticket_id} mislukt: Sessie verlopen."
            else:
                return False, f"Ticket {ticket_id} mislukt: Status {response.status_code}, Response: {response.text[:100]}"
                
        except requests.exceptions.RequestException as e:
            return False, f"Ticket {ticket_id} mislukt door request-fout: {e}"

def run_daily_test():
    """Voert de load-test uit met concurrency om de belasting beter te simuleren."""
    tester = LoadTester(TARGET_URL, USERNAME, PASSWORD)
    
    if not tester.login():
        logging.error("Inloggen is mislukt. De test wordt afgebroken.")
        return

    total_seconds = WORKDAY_HOURS * 3600
    # De gemiddelde vertraging bepaalt hoe snel nieuwe taken aan de pool worden toegevoegd.
    avg_delay_between_tasks = total_seconds / TICKETS_PER_DAY
    
    logging.info(f"--- Start van de dagelijkse load-test ---")
    logging.info(f"Doel: {TICKETS_PER_DAY} tickets in {WORKDAY_HOURS} uur.")
    logging.info(f"Maximale concurrency: {MAX_CONCURRENT_WORKERS} workers.")
    
    success_count = 0
    failure_count = 0
    
    # Gebruik een ThreadPoolExecutor om taken concurrent uit te voeren
    with ThreadPoolExecutor(max_workers=MAX_CONCURRENT_WORKERS) as executor:
        futures = {executor.submit(tester.create_ticket, i): i for i in range(1, TICKETS_PER_DAY + 1)}
        
        for future in as_completed(futures):
            success, message = future.result()
            if success:
                success_count += 1
                logging.info(f"  -> ✅ {message}")
            else:
                failure_count += 1
                logging.warning(f"  -> ❌ {message}")
            
            # Wacht een korte, willekeurige tijd om de stroom van nieuwe tickets te simuleren.
            # Dit is niet strikt noodzakelijk, maar kan de test spreiden.
            time.sleep(random.uniform(avg_delay_between_tasks * 0.5, avg_delay_between_tasks * 1.5))


    print("\n" + "="*50)
    print("--- Einde van de dagelijkse load-test ---")
    print(f"Totaal succesvol aangemaakt: {success_count}/{TICKETS_PER_DAY}")
    print(f"Totaal mislukt:              {failure_count}/{TICKETS_PER_DAY}")
    print("="*50)

if __name__ == "__main__":
    run_daily_test()
```

### Stappenplan van de Test

1.  **Voorbereiding VM:** Een schone Windows VM wordt opgestart.
2.  **Bouw de Applicatie:** De te testen versie van de code wordt gebouwd tot een `PyDesk.exe` bestand, volgens de instructies in de "[Zelf Bouwen](Zelf-Bouwen)" handleiding.
3.  **Deploy op VM:**
    *   De `PyDesk.exe` wordt naar de VM gekopieerd en gestart.
    *   Python en de `requests` bibliotheek worden op de VM geïnstalleerd.
    *   Het `load_test.py` script wordt naar de VM gekopieerd en geconfigureerd met het juiste wachtwoord.
4.  **Voer de Test uit:** Op de VM wordt het `load_test.py` script gestart in een aparte terminal. Dit proces wordt gedurende 3-4 opeenvolgende dagen herhaald.
5.  **Monitoring & Analyse:** Na de testperiode wordt de applicatie geanalyseerd:
    *   **Responsiviteit:** Hoe snel laden de ticketlijsten met ~1200-1600 tickets? Werken filteren en sorteren nog steeds vlot?
    *   **Systeemprestaties:** Het CPU- en geheugengebruik van `PyDesk.exe` wordt gecontroleerd in Taakbeheer. Is het stabiel gebleven of is er sprake van een "memory leak"?
    *   **Data-integriteit:** De `tickets.db` wordt gecontroleerd om te bevestigen dat alle data correct is weggeschreven.

Dit rigoureuze, realistische testproces geeft het vertrouwen om de geteste code te mergen naar de `main` branch en een nieuwe, stabiele release te publiceren.

---