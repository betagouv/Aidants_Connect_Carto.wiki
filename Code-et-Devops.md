## Stack technique

- Backend : Python (Django) + PostgreSQL
- Frontend : Templates HTML dans Django, quelques librairies JS comme Leaflet, FullCalendar ou YoHours (sur certaines pages)

## Github

### Code & documentation

- Code : https://github.com/betagouv/Aidants_Connect_Carto
- Wiki : ici :)

### Donnée

- Schéma de donnée (au format Table Schema) : https://github.com/betagouv/Aidants_Connect_Carto/tree/master/schema
- Modèle de donnée de l'application (Django) : https://github.com/betagouv/Aidants_Connect_Carto/blob/master/aidants_connect_carto/apps/core/models.py (voir aussi le swagger dans l'interface : https://carto.aidantsconnect.beta.gouv.fr/api/swagger/)
- Jeux de données (par fournisseur de donnée, au format csv) : https://github.com/betagouv/Aidants_Connect_Carto/tree/master/data (voir aussi [cette page du wiki (peut-être pas à jour...)](https://github.com/betagouv/Aidants_Connect_Carto/wiki/Donn%C3%A9e-:-liste-des-jeux-de-donn%C3%A9es)

Voir les autres pages du wiki pour comprendre comment l'on passe de jeux de données bruts, à des jeux de données respectant le modèle de donnée (et donc prêts à êtres importés dans l'application).

## Hébergement

L'application est hébergée sur Scalingo.

### Integ

- Scalingo `osc-fr1`
- Nom : `carto-aidants-connect-integ`
- Url : https://carto-aidants-connect-integ.osc-fr1.scalingo.io/

### Production

- Scalingo `osc-fr1`
- Nom : `carto-aidants-connect-prod`
- Url : https://carto.aidantsconnect.beta.gouv.fr/

## Interface

- URL : https://carto.aidantsconnect.beta.gouv.fr/
- Jeux de données importés dans l'interface ? https://carto.aidantsconnect.beta.gouv.fr/datasets
- Swagger du modèle de donnée (Django) : https://carto.aidantsconnect.beta.gouv.fr/api/swagger/