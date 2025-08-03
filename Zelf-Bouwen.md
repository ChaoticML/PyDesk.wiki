Oké, laatste wiki-pagina! Laten we de "Zelf Bouwen" instructies volledig bijwerken met de nieuwe naam **PyDesk** en de laatste aanbevelingen.

Hier is de volledig gecorrigeerde en bijgewerkte versie.

---

**Volledig Gecorrigeerd Bestand: Wiki-pagina "Zelf Bouwen"**

```markdown
# Zelf Bouwen

Deze handleiding beschrijft hoe u **PyDesk** vanuit de broncode kunt bouwen. Dit is de aanbevolen methode voor alle gebruikers, omdat het u in staat stelt een eigen, uniek en veilig hoofdwachtwoord in te stellen. Het is ook de juiste start als u de code wilt inspecteren of bijdragen wilt leveren.

---

### Vereisten

Voordat u begint, zorg ervoor dat de volgende software is geïnstalleerd op uw systeem:

*   **Python 3.11:** Download van [python.org](https://www.python.org/downloads/).
*   **Git:** Download van [git-scm.com](https://git-scm.com/downloads/).
*   **uv (aanbevolen):** De snelste manier om Python-pakketten te beheren. Instructies op [astral.sh](https://docs.astral.sh/uv/getting-started/installation/).
    *(Als alternatief kunt u `pip` en `venv` gebruiken.)*

---

### Stappenplan

Volg de onderstaande stappen om **PyDesk** te klonen, te configureren en te bouwen.

#### 1. Repository Klonen

Open een terminal of command-prompt en kloon de **PyDesk** repository:

```bash
git clone https://github.com/ChaoticML/PyDesk.git
cd PyDesk
```

#### 2. Virtuele Omgeving Instellen en Afhankelijkheden Installeren

Het wordt sterk aanbevolen om een virtuele omgeving te gebruiken.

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

Dit is de **belangrijkste stap** voor de beveiliging. U genereert nu de cryptografische hash van uw gewenste hoofdwachtwoord.

1.  Zorg dat uw virtuele omgeving geactiveerd is.
2.  Open een Python-shell in uw terminal met `uv python`.
3.  Voer de volgende twee regels code in (druk na elke regel op Enter):
    ```python
    from werkzeug.security import generate_password_hash
    print(generate_password_hash('jouw_super_geheime_wachtwoord'))
    ```
    **Vervang `'jouw_super_geheime_wachtwoord'` door een sterk en uniek wachtwoord dat u wilt gebruiken.** Dit wachtwoord beschermt de toegang tot de applicatie en versleutelt uw vertrouwelijke notities.
4.  De output is een lange string die begint met `scrypt:` of `pbkdf2:`. **Kopieer deze hele string.**

#### 4. `config/settings.py` Bijwerken

1.  Open het bestand `config/settings.py` in de `PyDesk` map.
2.  Zoek de `USERS` dictionary en vervang de placeholder hash met de hash die u zojuist hebt gegenereerd.

    **Voorbeeld:**
    ```python
    # config/settings.py

    USERS = {
        "admin": "scrypt:32768:8:1$uw-unieke-gegenereerde-hash-komt-hier"
    }
    ```
3.  Sla het bestand op.

#### 5. De Applicatie Lokaal Draaien (Testen)

U kunt de applicatie nu testen voordat u het `.exe`-bestand bouwt:

```bash
# Zorg dat de virtuele omgeving nog geactiveerd is
uv python run.py
```
De applicatie start op `http://127.0.0.1:5001/` en opent in uw browser. U kunt nu inloggen met de gebruikersnaam `admin` en het wachtwoord waarvoor u de hash hebt gemaakt.

#### 6. Het `.exe`-bestand Bouwen met PyInstaller

Nadat u de applicatie lokaal heeft getest, kunt u het uitvoerbare `.exe`-bestand bouwen:

```bash
# Bouw de applicatie en geef het .exe-bestand direct de juiste naam
pyinstaller --onefile --windowed --add-data "app;app" --add-data "config;config" --name PyDesk run.py
```

*   `--onefile`: Bundelt alles in één enkel `.exe`-bestand.
*   `--windowed`: Voorkomt dat er een consolevenster verschijnt bij het opstarten.
*   `--add-data "app;app"` & `--add-data "config;config"`: Cruciaal om alle benodigde bestanden (templates, css, settings) in de bundel op te nemen.
*   `--name PyDesk`: Geeft het uitvoerbare bestand de naam `PyDesk.exe`.

Na een succesvolle build vindt u het bestand **`PyDesk.exe`** in de `dist/` map. Dit is uw persoonlijke, veilige versie van de applicatie.

---