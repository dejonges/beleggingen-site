# beleggingen-site

Publiceert het beleggingsdashboard uit de privé repo `dejonges/beleggingen` als **met wachtwoord versleutelde** pagina op GitHub Pages: https://dejonges.github.io/beleggingen-site/

Deze repo bevat geen data. De workflow *Dashboard publiceren* haalt de privé repo op, bouwt de pagina (`scripts/build_static.py` daar), versleutelt ze met [staticrypt](https://github.com/robinmoisson/staticrypt) en zet enkel de versleutelde versie online. Hij draait elke ochtend en elke beursdag na het ophalen van de koersen, en manueel via Actions → Dashboard publiceren → Run workflow.

Secrets (Settings → Secrets and variables → Actions):

- `DASHBOARD_PASSWORD`: wachtwoord van het dashboard.
- `DATA_REPO_TOKEN`: fine-grained token met *Contents: Read-only* op `dejonges/beleggingen`.

Pages: Settings → Pages → Source: GitHub Actions.
