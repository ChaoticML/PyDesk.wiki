## Zelf Bouwen

Deze handleiding beschrijft hoe u HESK Lite vanuit de broncode kunt bouwen. Dit is handig als u de code wilt inspecteren, bijdragen wilt leveren, of uw eigen `.exe`-bestand wilt genereren met een **aangepast hoofdwachtwoord** voor de authenticatie.

---

### Vereisten

Voordat u begint, zorg ervoor dat de volgende software is geïnstalleerd op uw systeem:

*   **Python 3.11:** Download van [python.org](https://www.python.org/downloads/).
*   **Git:** Download van [git-scm.com](https://git-scm.com/downloads/).
*   **uv (aanbevolen virtuele omgeving manager):** Download van [uv](https://docs.astral.sh/uv/getting-started/installation/#__tabbed_1_2/).
    (Als alternatief kunt u `pip` en `venv` gebruiken, maar `uv` is een heel stuk vlotter.)
---

### Stappenplan

Volg de onderstaande stappen om HESK Lite te klonen, te configureren en te bouwen.

#### 1. Repository Klonen

Open een terminal of command-prompt en kloon de HESK Lite repository:

```bash
git clone https://github.com/ChaoticML/Hesk-Lite.git
cd Hesk-Lite
```

#### 2. Virtuele Omgeving Instellen en Afhankelijkheden Installeren

Het wordt sterk aanbevolen om een virtuele omgeving te gebruiken om projectafhankelijkheden geïsoleerd te houden.

```bash
# Maak een virtuele omgeving aan met uv
uv venv

# Activeer de virtuele omgeving
# Op Windows:
.\.venv\Scripts\activate
# Op macOS/Linux:
source ./.venv/bin/activate

# Installeer alle benodigde Python-pakketten
uv pip install -r requirements.txt
```

#### 3. Hoofdwachtwoord Hash Genereren

Dit is een cruciale stap voor de beveiliging. U genereert nu de cryptografische hash van uw gewenste hoofdwachtwoord.

1.  Zorg dat uw virtuele omgeving geactiveerd is (zie stap 2).
2.  Open een Python-shell in uw terminal met `uv python`.
3.  Voer de volgende twee regels code in (druk na elke regel op Enter):
    ```python
    from werkzeug.security import generate_password_hash
    print(generate_password_hash('jouw_super_geheime_wachtwoord'))
    ```
    **Vervang `'jouw_super_geheime_wachtwoord'` door het daadwerkelijke wachtwoord dat u wilt gebruiken om in te loggen en versleutelde notities te ontsleutelen.** Kies een sterk en uniek wachtwoord!
4.  De output zal een lange string zijn die begint met `scrypt:` of `pbkdf2:`. **Kopieer deze hele string.**

#### 4. `config/settings.py` Bijwerken

1.  Open het bestand `config/settings.py` in de `Hesk-Lite` map.
2.  Vervang de placeholder hash (`"scrypt:32768:8:1$uei4xBji4Z6afAQw$2ef112b5e13e5aad4576149f9533adaa0bcf0aef211ffe99830834915d9c050834664b607ae332108ab3857a4618cdb1ad607f75ed2bf3b20e4e56296b6840f3"`) met de hash die u in de vorige stap hebt gegenereerd. U kunt de gebruikersnaam `"admin"` laten staan of deze wijzigen.

    **Voorbeeld `config/settings.py` (met uw gegenereerde hash):**
    ```python
    # config/settings.py

    USERS = {
        "admin": "scrypt:32768:8:1$uei4xBji4Z6afAQw$2ef112b5e13e5aad4576149f9533adaa0bcf0aef211ffe99830834915d9c050834664b607ae332108ab3857a4618cdb1ad607f75ed2bf3b20e4e56296b6840f3"
    }
    ```
3.  Sla het bestand op.

#### 5. De Applicatie Lokaal Draaien (Ontwikkelmodus)

U kunt de applicatie nu testen voordat u het .exe-bestand bouwt:

```bash
# Zorg dat de virtuele omgeving nog geactiveerd is
uv python run.py
```
De applicatie zal starten op `http://127.0.0.1:5001/` in uw browser. U kunt nu inloggen met de gebruikersnaam en het wachtwoord waarvoor u de hash hebt gegenereerd.

#### 6. Het `.exe`-bestand Bouwen met PyInstaller

Nadat u de applicatie lokaal heeft getest en tevreden bent, kunt u het uitvoerbare `.exe`-bestand bouwen:

```bash
# Zorg dat de virtuele omgeving nog geactiveerd is
# Bouw de applicatie
pyinstaller --onefile --windowed --add-data "app;app" --add-data "config;config" run.py
```

*   `--onefile`: Bundelt alles in één enkel `.exe`-bestand.
*   `--windowed`: Voorkomt dat er een Python-consolevenster verschijnt wanneer de applicatie wordt gestart.
*   `--add-data "app;app"`: Zorgt ervoor dat de `app` map (met templates, static files, en Python-modules) wordt opgenomen in de bundel.
*   `--add-data "config;config"`: Zorgt ervoor dat de `config` map (met `settings.py`) wordt opgenomen.

Na een succesvolle build vindt u het `.exe`-bestand in de `dist/` map, bijvoorbeeld `Hesk-Lite/dist/run.exe`. U kunt dit bestand hernoemen naar iets als `HeskLite.exe` voor gemak.

---

#### Belangrijke Opmerking over GitHub Actions

Voor officiële, stabiele releases van HESK Lite wordt de geautomatiseerde CI/CD-pijplijn via GitHub Actions gebruikt. Deze workflow zorgt voor een consistente en betrouwbare build van het `.exe`-bestand telkens wanneer een nieuwe versie-tag wordt aangemaakt in de repository. Deze handleiding is voor handmatige builds en aanpassingen.