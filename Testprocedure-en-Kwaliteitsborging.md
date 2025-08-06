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
import re
from concurrent.futures import ThreadPoolExecutor, as_completed
from threading import Lock

# ==============================================================================
# PyDesk - Geavanceerd Realistisch Lokaal Load Test Script
# ==============================================================================

# --- Configuratie ---
TARGET_URL = "http://127.0.0.1:5001"
USERNAME = "admin"
PASSWORD = "het-wachtwoord-voor-de-build" # Wachtwoord van de .exe die je test

TICKETS_TO_CREATE = 400     # Aantal tickets om per dag aan te maken
WORKDAY_HOURS = 8          # Verspreid de tickets over dit aantal uren
MAX_CONCURRENT_WORKERS = 5 # Aantal gelijktijdige "gebruikers". 5 is een goede, stabiele start.
ARCHIVE_PERCENTAGE = 75    # Percentage van de aangemaakte tickets dat aan het einde van de dag wordt gearchiveerd

# --- Logging Configuratie ---
logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(threadName)s - %(levelname)s - %(message)s')

# --- Realistische Testdata ---
REQUESTER_NAMES = ["Jan de Vries", "Pieter Janssen", "Marieke de Groot", "Karin van Dijk", "Fatima El Amrani"]
COMMON_ISSUES = [
    "Kan niet inloggen op de portal", "Printer 'PRN-02' geeft foutmelding 50.4",
    "Hulp nodig bij installatie van softwarepakket X", "Verbinding met de netwerkschijf (H:) is verbroken",
    "Wachtwoord reset nodig voor applicatie Y", "Blauw scherm bij opstarten laptop (BSOD)",
    "Outlook synchroniseert mijn e-mails niet meer"
]

class LoadTester:
    """Beheert de sessie en de logica voor het aanmaken en archiveren van tickets."""

    def __init__(self, target_url, username, password):
        self.target_url = target_url
        self.username = username
        self.password = password
        self.session = requests.Session()
        self.login_lock = Lock() # Voorkomt dat meerdere threads tegelijk proberen in te loggen

    def login(self, force_relogin=False):
        """Logt in, tenzij er al een geldige sessie is."""
        with self.login_lock:
            if not force_relogin and 'session' in self.session.cookies:
                return True # We zijn waarschijnlijk al ingelogd

            try:
                login_url = f"{self.target_url}/auth/login"
                payload = {'username': self.username, 'password': self.password}
                logging.info("Poging tot inloggen...")
                response = self.session.post(login_url, data=payload, allow_redirects=False, timeout=15)

                if response.status_code == 302 and 'session' in self.session.cookies:
                    logging.info("✅ Succesvol ingelogd en sessie is opgeslagen.")
                    return True
                else:
                    logging.error(f"❌ Inloggen mislukt! Status: {response.status_code}")
                    return False
            except requests.exceptions.RequestException as e:
                logging.error(f"❌ Fout tijdens inloggen: {e}")
                return False

    def _execute_request(self, method, url, data):
        """Voert een request uit en handelt sessieherstel af."""
        for attempt in range(3): # Probeer maximaal 3 keer
            try:
                response = self.session.request(method, url, data=data, timeout=15, allow_redirects=False)
                # Als we worden teruggestuurd naar de login, is de sessie ongeldig
                if response.status_code == 302 and '/auth/login' in response.headers.get('Location', ''):
                    logging.warning("Sessie verlopen. Poging tot opnieuw inloggen...")
                    if self.login(force_relogin=True):
                        continue # Probeer de originele request opnieuw
                    else:
                        return None, "Kon niet opnieuw inloggen"
                return response, None
            except requests.exceptions.RequestException as e:
                logging.warning(f"Request-fout: {e}. Poging {attempt + 1}/3...")
                time.sleep(2)
        return None, "Request mislukt na meerdere pogingen"


    def create_ticket(self, task_id):
        """Maakt één ticket aan. Retourneert (succes_status, bericht, ticket_id)."""
        create_url = f"{self.target_url}/create"
        ticket_data = {
            'requester_name': random.choice(REQUESTER_NAMES),
            'requester_phone': f'06-{random.randint(10000000, 99999999)}',
            'requester_email': f'test.{random.randint(1, 1000)}@pydesk-test.local',
            'title': f"Ticket {task_id}: {random.choice(COMMON_ISSUES)}",
            'description': f'Automatisch gegenereerd ticket.\nTimestamp: {datetime.datetime.now()}',
            'sensitive_notes': '', 'priority': random.choice(['Laag', 'Gemiddeld', 'Hoog'])
        }
        
        response, error = self._execute_request('POST', create_url, data=ticket_data)
        if error:
            return False, f"Ticket {task_id} aanmaken mislukt: {error}", None

        if response.status_code == 302 and '/ticket/' in response.headers.get('Location', ''):
            match = re.search(r'/ticket/(\d+)', response.headers.get('Location', ''))
            if match:
                ticket_id = int(match.group(1))
                return True, f"Ticket {ticket_id} succesvol aangemaakt", ticket_id
            return False, f"Ticket {task_id} aanmaken mislukt: ID niet gevonden in redirect.", None
        return False, f"Ticket {task_id} aanmaken mislukt: Status {response.status_code}", None

    def archive_ticket(self, ticket_id):
        """Archiveert een specifiek ticket."""
        update_url = f"{self.target_url}/ticket/{ticket_id}/update"
        status_choice = random.choice(['Resolved', 'Closed'])
        update_data = { 'status': status_choice, 'comment': f"Automatisch gearchiveerd als '{status_choice}'." }

        response, error = self._execute_request('POST', update_url, data=update_data)
        if error:
            return False, f"Ticket {ticket_id} archiveren mislukt: {error}"
            
        if response.status_code == 302 and f'/ticket/{ticket_id}' in response.headers.get('Location', ''):
            return True, f"Ticket {ticket_id} gearchiveerd als '{status_choice}'"
        return False, f"Ticket {ticket_id} archiveren mislukt: Status {response.status_code}"

def task_generator(num_tasks):
    """Genereert taken met een gespreide vertraging."""
    total_seconds = WORKDAY_HOURS * 3600
    avg_delay = total_seconds / num_tasks
    for i in range(1, num_tasks + 1):
        delay = random.uniform(avg_delay * 0.5, avg_delay * 1.5)
        time.sleep(delay)
        yield i

def run_daily_test():
    """Voert de volledige dagelijkse test uit, inclusief creatie en archivering."""
    tester = LoadTester(TARGET_URL, USERNAME, PASSWORD)
    if not tester.login():
        return

    logging.info(f"--- FASE 1: TICKETS AANMAKEN ({TICKETS_TO_CREATE} tickets over {WORKDAY_HOURS} uur) ---")
    created_ticket_ids = []
    
    with ThreadPoolExecutor(max_workers=MAX_CONCURRENT_WORKERS) as executor:
        # Dien taken geleidelijk in met de generator
        futures = {executor.submit(tester.create_ticket, task_id): task_id for task_id in task_generator(TICKETS_TO_CREATE)}

        for future in as_completed(futures):
            success, message, ticket_id = future.result()
            if success:
                created_ticket_ids.append(ticket_id)
                logging.info(f"✅ {message}")
            else:
                logging.warning(f"❌ {message}")
    
    logging.info(f"--- FASE 1 VOLTOOID: {len(created_ticket_ids)}/{TICKETS_TO_CREATE} tickets succesvol aangemaakt ---")

    if not created_ticket_ids:
        logging.info("Geen tickets om te archiveren. Test beëindigd.")
        return

    num_to_archive = int(len(created_ticket_ids) * (ARCHIVE_PERCENTAGE / 100))
    tickets_to_archive = random.sample(created_ticket_ids, num_to_archive)
    
    logging.info(f"\n--- FASE 2: TICKETS ARCHIVEREN ({num_to_archive} tickets) ---")
    time.sleep(5) # Kleine pauze tussen de fasen

    with ThreadPoolExecutor(max_workers=MAX_CONCURRENT_WORKERS) as executor:
        futures = {executor.submit(tester.archive_ticket, ticket_id): ticket_id for ticket_id in tickets_to_archive}

        for future in as_completed(futures):
            success, message = future.result()
            if success:
                logging.info(f"✅ {message}")
            else:
                logging.warning(f"❌ {message}")
                
    logging.info(f"--- FASE 2 VOLTOOID ---")
    print("\n" + "="*50 + "\n--- EINDE VAN DE DAGELIJKSE LOAD-TEST ---\n" + "="*50)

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