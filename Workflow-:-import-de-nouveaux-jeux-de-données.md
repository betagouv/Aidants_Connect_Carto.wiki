> Octobre-Novembre 2020

> Raphael ODINI

## Prérequis : avoir défini un modèle de donnée au format schema.json

- v1 du modèle de donnée accessible [ici](https://github.com/betagouv/Aidants_Connect_Carto/blob/master/data/schema/schema.json)
- documentation générale sur Table Schema [ici](https://github.com/betagouv/Aidants_Connect_Carto/wiki/Introduction-%C3%A0-Table-Schema)

## Etape 1 : Réception du jeu de données du fournisseur de données

- le jeu de données doit être au format `csv`

## Etape 2 : Création d’un fichier de correspondance (jeu de donnée <—> modèle de donnée)

- le fichier de correspondance sera au format `csv`
- exemple de fichier de correspondance [ici](https://github.com/betagouv/Aidants_Connect_Carto/blob/master/data/hub/hub_francilin/hub_francilin_import_config.csv)
- fichier vide pour se servir de base : à dupliquer et remplir [ici](https://github.com/betagouv/Aidants_Connect_Carto/blob/master/data/blank_import_config.csv)
- 3 colonnes : 
  - `modele` : tous les champs du modèle de donnée
  - `fichier` : les champs correspondants (si ils existent) dans le jeu de donnée reçu
  - `commentaire` : texte libre pour détailler (si besoin) le format du champs en entrée, ou les raisons pour lesquels ce champs n'est pas exploitable (e.g. trop de valeurs, champs présent mais vide, etc)

Quelques subtilités : 
- Il est possible d'avoir autant de champs `_meta_` que possible
- Pour mettre une valeur en dure lors de l'import, l'entourer de `///` (exemple : `"labels": "///France Services///"`)

## Etape 3 : Script pour transformer le jeu de donnée en jeu de donnée au bon format

- Ce script fait appel à des API externes (Base Adresse Nationale, OpenStreetMap) pour proprifier/homogénéiser le jeu de données en entrée
- `python manage.py transform_data_set_csv <fichier de correspondance>`
```
// Exemples d'usage
python manage.py transform_data_set_csv data/hub/hub_abc/hub_abc_import_config.csv
```

Une fois le jeu de donnée transformé, on peut le valider grâce à des outils comme [Validata](https://go.validata.fr/table-schema?schema_url=https%3A%2F%2Fraw.githubusercontent.com%2Fbetagouv%2FAidants_Connect_Carto%2Fmaster%2Fdata%2Fschema%2Fschema.json)

## Etape 4 : Script d'import du jeu de données dans l'outil de cartographie nationale actuel

- Ce script va importer le jeu de données transformé dans la base de donnée de l'application https://carto.aidantsconnect.beta.gouv.fr
- Ce script doit être lancé sur l'instance de production de l'application
- `python manage.py load_transformed_data_set_csv <fichier de correspondance>`

```
// Exemples d'usage
python manage.py load_transformed_data_set_csv data/hub/hub_abc/hub_abc_import_config.csv
```

## Etape 5 : Partage du jeu de données en open data, import dans d'autres applications

à définir

Exemples : DataGouv, ApiViz

## Annexes

### Pistes d'amélioration

- Rendre plus transparente l'étape 3 de transformation d'un jeu de donnée
  - extraire complètement le script de l'application
  - proposer un interface pour permettre aux fournisseurs de données de le réaliser eux-mêmes
  - être plus clair sur les valeurs attendues/possibles de chaque champs

### Images

![2020-11-10 Workflow import](https://user-images.githubusercontent.com/7147385/100472627-e81bb380-30dc-11eb-9607-b615b8ca35c5.png)