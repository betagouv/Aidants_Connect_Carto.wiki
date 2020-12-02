# Table Schema

Qu'est-ce qu'un schéma ?
> Les schémas de données permettent de décrire des modèles de données : quels sont les différents champs, comment sont représentées les données, quelles sont les valeurs possibles etc.
> Synonymes : modèle de données, modèle logique de données, schéma.

Quels bénéfices pour les jeux de données respectant le schéma de données ?
> - Le jeu de données créé peut être facilement croisé avec d’autres jeux de données conformes au schéma de données utilisé ;
> - L’interopérabilité des données et leur croisement est simplifié ;
> - Si le jeu de données que vous créez est une agrégation de plusieurs fichiers produits par différents acteurs, la formalisation et le partage d’un schéma de données facilite le travail d’agrégation des données - ce schéma devient donc un standard pour votre communauté ;
> - La formalisation d’un schéma de données assure une pérennité des fichiers dans le temps ;
> - La documentation d’un schéma de données existant est déjà rédigée et accessible.

**Table des matières**

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Guides](#guides)
- [Outils (création et validation)](#outils)
- Exemples
- Le modèle de donnée des lieux de l'inclusion numérique

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Guides

Etalab : Créer des schémas de données
- https://guides.etalab.gouv.fr/producteurs-schemas/

Frictionless : Spec technique
- https://specs.frictionlessdata.io/table-schema/

## Outils

### Création d'un modèle de donnée

> Je souhaite écrire mon modèle de donnée au format Table Schema.

Template de départ pour les dépôts contenant un schéma Table Schema
- https://github.com/etalab/tableschema-template

### Validation d'un modèle de donnée

> J'ai créé mon modèle de donnée au format Table Schema, comment être sûr qu'il est valide ?

Frictionless (package Python)
- https://pypi.org/project/frictionless/
```
frictionless validate --source-type schema data/schema/schema.json
```

### Validation d'un jeu de donnée

> J'ai un jeu de donnée, comment être sûr qu'il respecte bien le modèle de donnée ? Si il comporte des erreurs, lesquelles ?

Validata
- https://go.validata.fr/
- https://validata.etalab.studio/

Goodtables
- http://docs.goodtables.io/index.html

Etalab csv-gg (create forms from Table Schemas and let users create valid CSV rows)
- https://csv-gg.etalab.studio/
- https://github.com/etalab/csv-gg

Frictionless (package Python)
- https://pypi.org/project/frictionless/
```
frictionless validate --schema data/schema/schema.json data/schema/exemple-valide.csv
```

## Exemples de modèles de données (schema.json)

Répertoires de schémas français
https://schema.data.gouv.fr/

Autres exemples
- https://github.com/etalab/schema.data.gouv.fr/tree/master/aggregateur/data
- https://github.com/etalab/schema-stationnement
- https://git.opendatafrance.net/scdl/marches-publics/-/blob/master/schema.json

## Le modèle de donnée des lieux de l'inclusion numérique

Voir le dossier [`/schema`](https://github.com/betagouv/Aidants_Connect_Carto/tree/master/schema) du code. Voir aussi la page https://github.com/betagouv/Aidants_Connect_Carto/wiki/Sch%C3%A9ma-:-description-du-mod%C3%A8le-de-donn%C3%A9e-(v1)

### Comment proposer des champs à choix multiples avec ENUM ?

### choix multiples

```
with space after comma
(?:(?:^|, )(Dog|Cat|Bird|Mouse))+$
- "Dog, Cat"

without space after comma --> https://regexr.com/5djcs
(?:(?:^|,)(Dog|Cat|Bird|Mouse))+$
- "Dog,Cat"

without space after comma and allow empty
(?:(?:^|,)(|Dog|Cat|Bird|Mouse))+$
- "Dog,Cat,"
```

### champs à rajouter ?

- source_name
- source_id
- last_updated