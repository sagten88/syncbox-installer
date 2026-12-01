<p align="center"><img src="https://raw.githubusercontent.com/sagten88/syncbox-installer/main/banner.svg" alt="Syncbox: mail overzetten naar een andere mailbox" width="100%"></p>

# Syncbox installeren op Proxmox

Syncbox zet de mail van de ene mailbox over naar de andere: van een IMAP-server naar een andere IMAP-server, een
Exchange-server of Microsoft 365. Eenmalig, of doorlopend zodat nieuwe mail op de oude mailbox er vanzelf bij komt.
Syncbox zit in een **gesloten test**. Deze repository bevat alleen het installatiescript; de code zelf is nog privé.
Meedoen? Meld je aan via [agtenhosting.com/tools/syncbox](https://agtenhosting.com/tools/syncbox/).

## Installeren

Open de shell van je Proxmox-host (als root) en voer uit:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/sagten88/syncbox-installer/main/install.sh)"
```

Het script:

1. vraagt een paar dingen (containernummer, opslag, geheugen, netwerk), met standaardwaarden;
2. maakt een Debian 13-container (1 kern, 1 GB, 4 GB);
3. maakt een sleutel waarmee deze server de code mag **lezen**. **Stuur die sleutel naar de beheerder**;
   zodra die hem heeft toegevoegd, druk je op Enter en gaat de installatie verder;
4. installeert Node.js en alleen een versie met een geldige handtekening van de beheerder;
5. stelt automatische updates in en toont het adres en de **installatiecode**.

## Na de installatie

- Open het adres dat het script toont (poort 3300) en kies met de installatiecode een wachtwoord.
- Kies een bron en een doel, controleer welke map waarheen gaat, en start.
- Syncbox werkt alleen op je **thuisnetwerk**.
- **Updates** gaan elke nacht vanzelf. Uitzetten of zelf bijwerken kan bij **Instellingen > Updates**, of in de
  container met `syncbox-update install`.

## Gemaakt met Claude

Syncbox en dit script zijn gebouwd met [Claude](https://claude.com/product/claude-code), de AI van Anthropic.
Agten Hosting bepaalt wat er gebouwd wordt, test het, en ondertekent en publiceert elke versie.

Licentie: [AGPL-3.0-or-later](LICENSE). Copyright © 2026 Agten Hosting.
