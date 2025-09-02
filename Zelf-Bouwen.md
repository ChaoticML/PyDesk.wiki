# Zelf Bouwen

Deze handleiding beschrijft hoe u **PyDesk** vanuit de broncode kunt bouwen. Dit is de **aanbevolen methode** voor alle gebruikers, omdat het u in staat stelt een eigen, uniek en veilig hoofdwachtwoord in te stellen. Het is ook de juiste start als u de code wilt inspecteren of bijdragen wilt leveren.

---

### Vereisten

Voordat u begint, zorg ervoor dat de volgende software is geïnstalleerd op uw systeem:

*   **Python 3.11:** Download van [python.org](https://www.python.org/downloads/).
*   **Git:** Download van [git-scm.com](https://git-scm.com/downloads/).
*   **uv (aanbevolen):** De snelste manier om Python-pakketten te beheren. Instructies op [astral.sh](https://docs.astral.sh/uv/getting-started/installation/).
    *(Als alternatief kunt u `pip` en `venv` gebruiken, maar deze gids volgt de `uv` workflow.)*

---

### Stappenplan

Volg de onderstaande stappen om **PyDesk** te klonen, te configureren en te bouwen.

#### 1. Repository Klonen

Open een terminal (Command Prompt, PowerShell, of Terminal) en kloon de **PyDesk** repository:

```bash
git clone https://github.com/ChaoticML/PyDesk.git
cd PyDesk
```

#### 2. Virtuele Omgeving Instellen en Afhankelijkheden Installeren

Het is essentieel om een virtuele omgeving te gebruiken om conflicten met andere Python-projecten te voorkomen.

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

Dit is de **belangrijkste stap** voor de beveiliging van uw applicatie. U genereert nu de cryptografische hash van uw gewenste hoofdwachtwoord.

1.  Zorg dat uw virtuele omgeving geactiveerd is.
2.  Start een interactieve Python-shell in uw terminal:
    ```bash
    uv python
    ```
3.  Voer de volgende twee regels code in (druk na elke regel op Enter):
    ```python
    from werkzeug.security import generate_password_hash
    print(generate_password_hash('jouw_super_geheime_wachtwoord'))
    ```
    **Vervang `'jouw_super_geheime_wachtwoord'` door een sterk en uniek wachtwoord dat u wilt gebruiken.** Dit wachtwoord beschermt de toegang tot de applicatie en versleutelt uw vertrouwelijke notities.

4.  De output is een lange string die begint met `scrypt:`. **Kopieer deze hele string.**

#### 4. `config/settings.py` Bijwerken

1.  Open het bestand `config/settings.py` in de `PyDesk` map met een teksteditor.
2.  Zoek de `USERS` dictionary en vervang de placeholder hash met de hash die u zojuist hebt gekopieerd.

    **Voorbeeld:**
    ```python
    # config/settings.py

    USERS = {
        "admin": "scrypt:32768:8:1$uw-unieke-gegenereerde-hash-komt-hier"
    }
    ```
3.  Sla het bestand op en sluit de editor.

#### 5. De Applicatie Lokaal Draaien (Testen)

Voordat u de definitieve applicatie bouwt, is het een goed idee om te controleren of alles werkt.

```bash
# Zorg dat de virtuele omgeving nog geactiveerd is
uv python run.py
```
De applicatie start op `http://127.0.0.1:5001/`. Uw browser zou automatisch moeten openen. U kunt nu inloggen met de gebruikersnaam `admin` en het wachtwoord waarvoor u de hash hebt gemaakt.

#### 6. Het `.exe`-bestand Bouwen met het `run.spec` bestand

De complexiteit van het bundelen (inclusief alle modules, templates en data-bestanden) wordt nu beheerd door het `run.spec`-bestand dat al in de repository aanwezig is. Dit maakt de build-stap heel eenvoudig en betrouwbaar.

```bash
# Bouw de applicatie met behulp van het vooraf geconfigureerde .spec-bestand
pyinstaller run.spec
```

**Wat doet dit commando?**
Het `run.spec` bestand bevat alle instructies die PyInstaller nodig heeft, zoals:
*   Bundelen tot één enkel `.exe`-bestand (`--onefile`).
*   Het verbergen van het consolevenster (`--windowed`).
*   Het correct meenemen van alle benodigde mappen en bestanden (zoals `templates`, `static`, `database.py`, en data voor `matplotlib`).
*   Het expliciet includeren van modules die PyInstaller soms mist (zoals `waitress` en `markdown`).

Na een succesvolle build vindt u het bestand **`PyDesk.exe`** in de nieuw aangemaakte `dist/` map.

---

### Volgende Stappen

Gefeliciteerd! U heeft nu uw eigen, persoonlijke en veilige versie van PyDesk gebouwd.

U kunt de `PyDesk.exe` uit de `dist/` map kopiëren naar elke gewenste locatie op uw computer (bijvoorbeeld uw Bureaublad) en vanaf daar starten. De rest van de projectbestanden heeft u niet meer nodig om de applicatie te draaien.