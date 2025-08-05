# Testprocedure en Kwaliteitsborging

Om de stabiliteit, prestaties en betrouwbaarheid van **PyDesk** te garanderen, wordt elke belangrijke versie onderworpen aan een gestandaardiseerde load-test. Dit proces fungeert als een laatste kwaliteitscontrole voordat een nieuwe versie wordt vrijgegeven.

De tests worden meerdere dagen uitgevoerd in een gecontroleerde virtuele omgeving, gehost op een Dell PowerEdge R630 server, om een realistische en geïsoleerde testomgeving te simuleren.

### Testomgeving

*   **Server Hardware:** Dell PowerEdge R630
*   **Hypervisor:** Proxmox VE
*   **Gast-VM:** Een schone installatie van Windows 10 en 11 Pro met 4 vCPU's en 8GB RAM.
*   **Test Script:** Een op maat gemaakt Python-script dat gebruikmaakt van de `requests`-bibliotheek om de applicatie-API te belasten.

### Load Test Script

Het doel van het script is om in korte tijd een grote hoeveelheid realistische gebruikersacties te simuleren. De primaire focus ligt op het aanmaken van nieuwe tickets, omdat dit de meest voorkomende en database-intensieve operatie is.

**Voorbeeld van een basis-loadtestscript (`load_test.py`):**
```python
import requests
import random
import time

# --- Configuratie ---
BASE_URL = "http://<IP-ADRES-VAN-VM>:5001"  # Vervang door het IP van de VM
NUM_TICKETS = 200  # Aantal tickets om aan te maken
SESSION_COOKIE = None # Wordt na de eerste login ingesteld

# Inloggegevens (deze moeten overeenkomen met de gebouwde .exe)
USERNAME = "admin"
PASSWORD = "het-wachtwoord-voor-de-build"

def login():
    """Logt in bij de applicatie om een sessie-cookie te krijgen."""
    global SESSION_COOKIE
    try:
        login_url = f"{BASE_URL}/auth/login"
        payload = {'username': USERNAME, 'password': PASSWORD}
        response = requests.post(login_url, data=payload, allow_redirects=False)
        
        if response.status_code == 302: # 302 is een succesvolle redirect na login
            SESSION_COOKIE = response.cookies.get_dict()
            print("Succesvol ingelogd.")
            return True
        else:
            print(f"Inloggen mislukt, status code: {response.status_code}")
            return False
    except requests.exceptions.RequestException as e:
        print(f"Fout tijdens inloggen: {e}")
        return False

def create_ticket(session_cookies):
    """Maakt één willekeurig ticket aan."""
    try:
        create_url = f"{BASE_URL}/create"
        priorities = ['Laag', 'Gemiddeld', 'Hoog']
        
        ticket_data = {
            'requester_name': f'Test Gebruiker {random.randint(1, 100)}',
            'requester_phone': f'06-{random.randint(10000000, 99999999)}',
            'requester_email': f'test.{random.randint(1, 1000)}@voorbeeld.nl',
            'title': f'Automatisch test ticket #{random.randint(1000, 9999)}',
            'description': 'Dit is een automatisch gegenereerd ticket voor een load-test.',
            'sensitive_notes': 'Geen gevoelige info in deze test.',
            'priority': random.choice(priorities)
        }
        
        response = requests.post(create_url, data=ticket_data, cookies=session_cookies)
        
        if response.status_code == 200:
            return True
        else:
            print(f"  -> Fout bij aanmaken ticket, status code: {response.status_code}")
            return False
            
    except requests.exceptions.RequestException as e:
        print(f"  -> Fout bij request: {e}")
        return False

if __name__ == "__main__":
    if login():
        print(f"Starten met het aanmaken van {NUM_TICKETS} tickets...")
        success_count = 0
        start_time = time.time()
        
        for i in range(NUM_TICKETS):
            print(f"Ticket {i + 1}/{NUM_TICKETS} aanmaken...")
            if create_ticket(SESSION_COOKIE):
                success_count += 1
            time.sleep(0.1) # Kleine pauze om de server niet te DDOS'en
            
        end_time = time.time()
        duration = end_time - start_time
        
        print("\n--- Test Voltooid ---")
        print(f"Succesvol aangemaakt: {success_count}/{NUM_TICKETS}")
        print(f"Totale duur: {duration:.2f} seconden")
        if NUM_TICKETS > 0:
            print(f"Gemiddelde tijd per ticket: {(duration/NUM_TICKETS)*1000:.2f} ms")
```

### Stappenplan van de Test

1.  **Voorbereiding VM:** Een schone VM wordt opgestart om ervoor te zorgen dat er geen conflicterende software of processen zijn.
2.  **Bouw de Applicatie:** De laatste versie van de `optimizations` branch wordt gebouwd tot een `PyDesk.exe` bestand, volgens de instructies in de "[Zelf Bouwen](Zelf-Bouwen)" handleiding.
3.  **Start de Applicatie op de VM:** De `PyDesk.exe` wordt naar de VM gekopieerd en gestart. Het IP-adres van de VM wordt genoteerd.
4.  **Voer het Test Script uit:** Vanaf de hostmachine (of een andere VM in hetzelfde netwerk) wordt het `load_test.py` script uitgevoerd, gericht op het IP-adres van de gast-VM.
5.  **Monitoring:** Tijdens de test worden de prestaties van de gast-VM gemonitord via de Hypervisor-console en Windows Taakbeheer. De focus ligt op CPU-gebruik, geheugengebruik en eventuele fouten in de server-console.

### Succescriteria

De test wordt als succesvol beschouwd als aan de volgende criteria is voldaan:

*   **Applicatiestabiliteit:** De `PyDesk.exe` applicatie crasht niet tijdens of na de test.
*   **Systeemprestaties:** Het CPU- en geheugengebruik van de VM blijven binnen acceptabele grenzen en keren na de test terug naar een normaal niveau.
*   **Responsiviteit:** Alle requests worden succesvol verwerkt (d.w.z. `success_count` is gelijk aan `NUM_TICKETS`). De gemiddelde tijd per ticket blijft laag.
*   **Data-integriteit:** Een handmatige controle van de `tickets.db` op de VM bevestigt dat alle 200 tickets correct en zonder corrupte data zijn weggeschreven.

Dit rigoureuze testproces fungeert als een laatste kwaliteitscontrole en geeft het vertrouwen om de geteste code te mergen naar de `main` branch en een nieuwe, stabiele release te publiceren.

---