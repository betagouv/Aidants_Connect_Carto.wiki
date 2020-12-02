Ce wiki permet de documenter certains aspects du projet et du code.

Rappel: ce projet est en cours de développement, rien n'est définitif :)

## Introduction

TODO

[[Timeline|Timeline]]


## Code

Le code est open-source, et hébergée dans ce repository Github.

Pour avoir plus de détails sur le code de l'application, mais aussi les scripts d'import, voir la page [[Code et Devops|Code et Devops]].


## Schéma (modèle de donnée)

Nous avons défini une première version d'un modèle de donnée "des lieux de l'inclusion numérique".
- La version actuelle de ce schéma se trouve dans le dossier [`/schema`](https://github.com/betagouv/Aidants_Connect_Carto/tree/master/schema) du code.
- Une description détaillée (champ par champ) du modèle de donnée est accessible sur la page [[Schéma : description du modèle de donnée (v1)|Schéma : description du modèle de donnée (v1)]]

Ce schéma respecte le standard Table Schema. Pour en savoir plus, voir la page [[Schéma : introduction à Table Schema|Schéma : introduction à Table Schema]].

## Donnée

### Jeux de données

Tous les jeux de données reçus à date sont dans le dossier [`/data`](https://github.com/betagouv/Aidants_Connect_Carto/tree/master/data) du code.

Ceux qui sont ensuite importés dans l'interface apparaissent sur la page [/datasets](https://carto.aidantsconnect.beta.gouv.fr/datasets) de l'interface.

voir aussi la page [[Donnée : liste des jeux de données|Donnée : liste des jeux de données]].

### Import

Que se passe-t-il lorsqu'un nouveau jeu de donnée est reçu ? Comment le faire respecter le schéma défini au-dessus ? Comment l'importer dans l'application ? Toutes ces questions sont répondues dans la page [[Workflow : import de nouveaux jeux de données|Workflow : import de nouveaux jeux de données]]

