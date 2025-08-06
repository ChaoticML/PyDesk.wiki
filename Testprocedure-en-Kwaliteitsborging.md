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

# ==============================================================================
# PyDesk - Realistische Lokale Load Test Script
# ==============================================================================

# --- Configuratie ---
TARGET_URL = "http://127.0.0.1:5001"
USERNAME = "admin"
PASSWORD = "het-wachtwoord-voor-de-build" # Wachtwoord van de .exe die je test

TICKETS_PER_DAY = 400  # Aantal tickets om per dag aan te maken
WORKDAY_HOURS = 8      # Verspreid de tickets over dit aantal uren

# --- Globale Variabelen ---
SESSION_COOKIE = None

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

def login():
    """Logt in en slaat de sessie-cookie op. Retourneert True bij succes."""
    global SESSION_COOKIE
    try:
        login_url = f"{TARGET_URL}/auth/login"
        payload = {'username': USERNAME, 'password': PASSWORD}
        print("Poging tot inloggen...")
        response = requests.post(login_url, data=payload, allow_redirects=False, timeout=10)
        
        if response.status_code == 302 and 'session' in response.cookies:
            SESSION_COOKIE = response.cookies.get_dict()
            print("✅ Succesvol ingelogd.")
            return True
        else:
            print(f"❌ Inloggen mislukt! Status: {response.status_code}")
            return False
    except requests.exceptions.RequestException as e:
        print(f"❌ Fout tijdens inloggen: {e}")
        return False

def create_ticket():
    """Maakt één realistisch ticket aan. Probeert opnieuw in te loggen bij sessiefout."""
    global SESSION_COOKIE
    if not SESSION_COOKIE:
        if not login():
            return False, "Kon niet inloggen"

    try:
        create_url = f"{TARGET_URL}/create"
        priorities = ['Laag', 'Gemiddeld', 'Hoog']
        
        ticket_data = {
            'requester_name': random.choice(REQUESTER_NAMES),
            'requester_phone': f'06-{random.randint(10000000, 99999999)}',
            'requester_email': f'test.{random.randint(1, 1000)}@pydesk-test.local',
            'title': random.choice(COMMON_ISSUES),
            'description': f'Dit is een automatisch gegenereerd ticket.\nDetails: {random.choice(COMMON_ISSUES)}.\nTimestamp: {datetime.datetime.now()}',
            'sensitive_notes': '',
            'priority': random.choice(priorities)
        }
        
        response = requests.post(create_url, data=ticket_data, cookies=SESSION_COOKIE, timeout=10)
        
        if response.status_code == 302 and '/ticket/' in response.headers.get('Location', ''):
            return True, "Ticket succesvol aangemaakt"
        elif response.status_code == 302 and '/auth/login' in response.headers.get('Location', ''):
            print("Sessie verlopen, probeer opnieuw in te loggen...")
            SESSION_COOKIE = None
            return create_ticket()
        else:
            return False, f"Fout bij aanmaken, status: {response.status_code}"
            
    except requests.exceptions.RequestException as e:
        return False, f"Fout bij request: {e}"

def run_daily_test():
    """Voert de load-test uit voor één dag, verspreid over de geconfigureerde uren."""
    total_seconds = WORKDAY_HOURS * 3600
    avg_delay = total_seconds / TICKETS_PER_DAY
    
    print(f"\n--- Start van de dagelijkse load-test ---")
    print(f"Doel: {TICKETS_PER_DAY} tickets in {WORKDAY_HOURS} uur.")
    print(f"Gemiddelde wachttijd tussen tickets: {avg_delay:.2f} seconden.")

    success_count = 0
    for i in range(TICKETS_PER_DAY):
        delay = random.uniform(avg_delay * 0.5, avg_delay * 1.5)
        print(f"\n({datetime.datetime.now().strftime('%H:%M:%S')}) Wachten voor {delay:.2f}s...")
        time.sleep(delay)
        
        print(f"Ticket {i + 1}/{TICKETS_PER_DAY} aanmaken...")
        success, message = create_ticket()
        if success:
            success_count += 1
            print(f"  -> ✅ {message}")
        else:
            print(f"  -> ❌ {message}")
            time.sleep(10)

    print("\n--- Einde van de dagelijkse load-test ---")
    print(f"Totaal succesvol aangemaakt: {success_count}/{TICKETS_PER_DAY}")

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