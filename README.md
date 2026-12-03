# Klant-template

1. Kopieer `.devcontainer/` naar de root van de klantrepo.
2. Vervang in `devcontainer.json`:
   - `KLANTNAAM` (2x: in `name` en in de volumenaam; kleine letters, geen spaties)
   - `AZURE_TENANT_ID`
3. Starten:
   ```bash
   devpod up . --id KLANTNAAM --ide vscode
   ```
4. Eenmalig inloggen: `azl`, en daarna `az account set -s "<subscription>"`.

Bij elke start laat de container zien of je ingelogd bent, en waarschuwt hij als de
actieve tenant niet die van de klant is.

Login van een klant verwijderen: `docker volume rm azure-cli-KLANTNAAM`
