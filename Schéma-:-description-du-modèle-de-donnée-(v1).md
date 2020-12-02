# But de ce document

Présenter une première version du modèle de donnée générique : les champs clés ainsi que leur format.
> - Le nom des colonnes des fichier csv est flexible, il suffira ensuite de mapper le nom de la colonne avec le nom du champ générique
> - Des ajustement sont bien sûr possible après concertation lors des ateliers ou des retours utilisateurs/fournisseurs de données

Ce document n'est pas nécessairement à jour !
> - Il a été créé à l'automne 2020 par Raphael ODINI @raphodn
> - Il a servi de documentation détaillé pour la première version de notre schéma de donnée (schema.json au format Table Schema. Plus d'infos sur Table Schema [ici](https://github.com/betagouv/Aidants_Connect_Carto/wiki/Sch%C3%A9ma-:-introduction-%C3%A0-Table-Schema))
> - **Le mieux est de regarder en parallèle le schema.json actuel** [ici](https://github.com/betagouv/Aidants_Connect_Carto/tree/master/schema)

**Table des matières**

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Liste des champs clés](#liste-des-champs-cl%C3%A9s)
- [Liste des champs secondaires](#liste-des-champs-secondaires)
- [Détails des champs clés](#d%C3%A9tails-des-champs-cl%C3%A9s)
- [Détails des champs secondaires](#d%C3%A9tails-des-champs-secondaires)
- [Questions / réponses](#questions--r%C3%A9ponses)
- [Exemple complet](#exemple-complet)
- [Aller plus loin](#aller-plus-loin)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Liste des champs clés

> A fournir dans les fichiers csv

- [nom du lieu](#nom-du-lieu)
- [type de lieu](#type-de-lieu)
- [adresse complète du lieu](#adresse-du-lieu)
- [contact : téléphone](#contact--telephone)
- [contact : email](#contact--email)
- [contact : site web](#contact--site-web)
- [horaires d'ouverture (accès public)](#horaires-douverture)
- [tarifs (gratuit ?)](#tarifs)
- [services proposés](#services-proposés)
- [labels: France Services, Aidants Connect, APTIC, ...](#labels)

# Liste des champs secondaires

> A fournir optionnellement dans les fichiers csv

- [description du lieu](#description-du-lieu)
- [public cible (jeunes, demandeurs d'emplois, ...)](#public-cible)
- [modalités d'accès (libre, adhérents, sur rendez-vous, ...)](#modalités-daccès)
- [modalités d'accompagnement (individuel, collectif, ...)](#modalités-daccompagnement)
- [accessibilité (personnes à mobilité réduite, ...)](#accessibilité)
- [siret](#siret)
- [statut (public, privé, ...)](#statut)
- [nature juridique](#nature-juridique)
- [itinérant ?](#itinérant)
- [contact : page facebook](#contact--page-facebook)
- [nom de la structure porteuse](#nom-de-la-structure-porteuse)
- [date de dernière mise à jour du lieu](#date-de-dernière-mise-à-jour-du-lieu)


# Détails des champs clés

## nom du lieu

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`nom`|chaine de caractère libre|- `Médiathèque d'Oullins`|

## type de lieu

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|`type_lieu`|chaine de caractère, avec mapping|(voir la colonne à droite)|**UNE SEULE valeur possible**<br>- Centre social<br>- Organisme de sécurité sociale (CAF, CPAM, CARSAT, MSA...)<br>- Tiers-lieu & coworking, FabLab<br>- Association<br>- Maison de quartier<br>- Point Information Médiation Multi Services (PIMMS)<br>- Maison de Service au Public (MSAP)<br>- Bibliothèque / Médiathèque<br>- Organisme de formations<br>- Pôle Emploi<br>- Commune (Ville, CCAS, Centre Culturel...)<br>- Intercommunalité (EPCI)<br>- Administration / Collectivité territoriale<br>- Département (UTPAS, MDS, MDSI, UTAS...)<br>- Préfecture, Sous-Préfecture<br>- Autre / Inconnu|

## adresse du lieu

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|- `address_raw` (champ pour l'adresse brut fournie dans le CSV)|chaine de caractère, dans une ou plusieurs colonnes, avec post-processing|- `25 rue Paul Persil 47120 DURAS` (1 colonne)<br>- `2`, `Av. de la résistance`, `47550`, `Boé` (plusieurs colonnes)|

⚙️ champs post-processing (obtenus grâce à [l'API Adresse](https://adresse.data.gouv.fr/)) : `address_housenumber`, `address_street`, `address_postcode`, `address_citycode`, `address_city`, `address_departement_code`, `address_departement_name`, `address_region_name`, `latitude`, `longitude`

## contact : téléphone

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|- `contact_telephone`|chaine de caractère avec post-processing|`0123456789`|

⚙️ champ pre-processing. Exemple : 
- `01 23 45 67 89`
- `01.23.45.67.89`
- `01-23-45-67-89`
- `0123456789`

⚙️ champ post-processing : `contact_phone`. chaine de caractères sans espaces. Exemple : 
- `0123456789`

ℹ️ Il y a aussi un champ `contact_telephone_details` pour indiquer des détails en texte libre sur le téléphone (horaires, prix, ...). Exemple : `(0,06 €/mn + prix appel)  Un conseiller vous répond du lundi au vendredi de 9h à 16h00`

## contact : email

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`contact_email`|chaine de caractère au format email|- `mairie-stmartin-bois@wanadoo.fr`|

## contact : site web

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`contact_web`|chaine de caractère au format url|- `https://www.mairie-begles.fr/accueil-jeunesse/`|

## horaires d'ouverture

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|- `horaires_ouverture`|chaine de caractère, peut être fourni dans une ou plusieurs colonnes, avec post-processing pour le transformer au format OpenStreetMap||

⚙️ champ pre-processing : une ou plusieurs colonnes. Exemples : 
- `Du lundi au vendredi de 8h30 à 12h et de 14h à 17h30` (une colonne)
- `9h - 18h`, `14h00 à 18h30`, `9h - 18h`, `fermé` (plusieurs colonnes : Lundi, Mardi, ...)
- `Mo-Fr 09:00-19:00` (une colonne, directement au bon format)

⚙️ champ post-processing : `horaires_ouverture` (format de l'horaire au format OpenStreetMap, qui permet de générer facilement les horaires de la semaine, savoir si le lieu est ouvert maintenant, etc...). Exemples : 
- `Mo-Fr 09:00-19:00`
- `Mo-Th 08:00-18:00; Fr 10:00-18:00; Sa 08:30-12:30`

ℹ️ Il y a aussi un champ `opening_hours_details` pour indiquer des détails en texte libre sur les horaires. Exemple : `sur rendez-vous le Mardi`

## tarifs

### Option retenue

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|- `tarifs`|chaine de caractère, multi-valeur, avec mapping|- ``|**PLUSIEURS valeurs possibles**<br>- Gratuit<br>- Adhérent<br>- Payant<br>- (autres ? 📝 à compléter)|

### Autre option (non retenue)

> Si le lieu n'est pas 100% gratuit, l'indiquer dans le csv dans une colonne spécifique, avec les détails (texte libre).

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`gratuit`|vrai ou faux|généré automatiquement<br>Option 1 : <br>- `vrai` si la colonne n'existe pas, est vide ou est égale à 'Gratuit'<br>- `faux` si la colonne n'est pas vide<br>Option 2 : <br>- `vrai si la colonne est égale à Gratuit`<br>- `faux` sinon|
|`tarifs_details` (si `gratuit` est faux)|chaine de caractère libre|- `Gratuit pour les adhérents`|



> exemple ? voir Hinaura

## services proposés

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|- `services`|chaine de caractère, multi-valeur, avec mapping|- `Accompagnement aux démarches administratives en ligne,Acquisition de compétences numériques`|**PLUSIEURS valeurs possibles**<br>- Accès à un équipement informatique<br>- Accompagnement aux démarches administratives en ligne<br>- Acquisition de compétences numériques<br>- Évaluation de compétences numériques<br>- Pratiquer des activités récréatives numériques<br>- Vente de matériel informatique<br>- Stockage numérique sécurisé<br>- (autres ? 📝 à compléter)|

Exemple de services : 
```
Accès à un équipement informatique
Accompagnement aux démarches administratives en ligne
Acquisition de compétences numériques
Évaluation de compétences numériques
Pratiquer des activités récréatives numériques
Vente de matériel informatique
Stockage numérique sécurisé
```

Exemple d'équipements à disposition : 
```
Ordinateur (fixe ou portable)
Réseau Wifi
Imprimante
Borne CAF
Scanner
Tablette
...
```

## labels

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|- `labels`|chaine de caractère, multi-valeur, avec mapping|- `APTIC, Aidants Connect, Label départemental`|**PLUSIEURS valeurs possibles**<br>- France Services<br>- Aidants Connect<br>- APTIC<br>- Fabriques de Territoire<br>- Grande École du Numérique<br>- (autres ? 📝 à compléter)|

ℹ️ Certaines valeurs, comme `Tiers-lieux` ou `EPN`, sont à mettre dans la colonne `type` 

# Détails des champs secondaires

## description du lieu

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`description`|chaine de caractère libre|- `Une courte ou longue description du lieu`|

## public cible

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|- `public_cible`|chaine de caractère, multi-valeur, avec mapping|- `Droits des étrangers` <br>- `Personnes en situation de handicap, Personnes en recherche d'emploi`|**PLUSIEURS valeurs possibles**<br>- Tout public<br>- Allocataires<br>- Demandeurs d'emploi<br>- Étrangers<br>- Familles<br>- Jeunes<br>- Personnes en situation de handicap<br>- Séniors|

ℹ️ Information au niveau du lieu. Le champs peut être différent à la maille service.

## modalités d'accès

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|- `modalites_acces`|chaine de caractère, multi-valeur, avec mapping|- ``|**PLUSIEURS valeurs possibles**<br>- Accès libre<br>- Sur inscription ou rendez-vous<br>- Public cible<br>- Adhérents|

ℹ️ Information au niveau du lieu. Le champs peut être différent à la maille service.

## modalités d'accompagnement

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|- `modalites_accompagnement`|chaine de caractère, multi-valeur, avec mapping|- ``|**PLUSIEURS valeurs possibles**<br>- Individuel<br>- Collectif|

ℹ️ Information au niveau du lieu. Le champs peut être différent à la maille service.

## accessibilité

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|- `accessibilite`|chaine de caractère, multi-valeur, avec mapping|- `Handicap visuel,Handicap auditif`|**PLUSIEURS valeurs possibles**<br>- `Handicap moteur`<br>- `Handicap visuel`<br>- `Handicap auditif`<br>- `Handicap intellectuel ou psychique`<br>- (autres ? 📝 à compléter)|

## siret

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`siret`|chaine de caractère libre|- ``|

## statut

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|`statut`|chaine de caractère, avec mapping|- ``|**UNE SEULE valeur possible**<br>- Public<br>- Privé<br>- Public-privé<br>- Autre / Inconnu|

## nature juridique

|Nom actuel du champ|Type de valeur|Exemples de valeur|Toutes les valeurs possibles actuellement|
|-|-|-|-|
|`nature_juridique`|chaine de caractère, avec mapping|- ``|**UNE SEULE valeur possible**<br>- Association<br>- Collectivité locale ou territoriale<br>- Coopérative d'Activités et d'Entrepreneur·es (CAE)<br>- Établissement public de coopération intercommunale (EPCI)<br>- Établissement public à caractère industriel et commercial (EPIC)<br>- Établissement public à caractère scientifique, culturel et professionnel (EPSCP)<br>- Groupement d'intérêt public (GIP)<br>- Société par actions simplifiée (SAS)<br>- Société à responsabilité limitée (SARL)<br>- Société par actions simplifiée unipersonnelle (SASU)<br>- société coopérative d’intérêt collectif (SCIC)<br>- Société coopérative et participative (SCOP)<br>- Société publique locale (SPL)<br>- Autre / Inconnu|

## itinérant

### Option 1

> Si le lieu est itinérant, l'indiquer dans le csv dans une colonne spécifique, avec les détails (texte libre).

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`itinerant`|vrai ou faux|généré automatiquement<br>- `vrai` si la colonne n'est pas vide<br>- `faux` si la colonne n'existe pas ou est vide|
|`itinerant_details` (si `itinerant` est vrai)|chaine de caractère|- ``|

### Option 2

> Si le lieu est itinérant, indiquer oui ou les détails (texte libre).

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|-|
|- `itinerant`|chaine de caractère|- ``<br>- `oui`<br>- `tous les Mardi dans un rayon de 15km`|

## contact : page facebook

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`contact_facebook`|chaine de caractère au format url|- `https://www.facebook.com/lacali.jeunesse`|

ℹ️ Il y a aussi `contact_twitter_url` et `contact_youtube_url`. Vous avez un autre lien à rajouter ? dites-le nous !

## nom de la structure porteuse

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`structure_porteuse`|chaine de caractère|- `Mairie de Bron`|

## date de dernière mise à jour du lieu

|Nom actuel du champ|Type de valeur|Exemples de valeur|
|-|-|-|
|`last_updated`|date|- `2020-08-30`|


# Questions / réponses

## chaine de caractère multi-valeur ?

Le champ peut contenir plusieurs valeur, séparés par une virgule `,`

## chaine de caractère avec mapping ?

Le champ doit rentrer dans une liste prédéfinie.

Il est possible de ne pas avoir exactement le même nom, pour cela un fichier de mapping sera disponible pour rattacher le nom à une des valeur de la liste.

Exemples : 
- type de lieu : `Espace de coworking` dans le csv --> mapping --> `Tiers-lieu & coworking, FabLab` dans la carto nationale

## chaine de caractère dans une ou plusieurs colonnes ?

Exemples : 
- adresse du lieu dans une colonne : `adresse du lieu` dans le csv
- adresse du lieu dans plusieurs colonnes : `Adresse postale`, `Code postal` et `Ville` dans le csv

## chaine de caractère avec post-processing ?

Le champ va être ensuite processé par l'application, en utilisant un script ou une API externe, afin de récupérer d'avantage d'informations.

Exemples : 
- adresse du lieu : 

## Comment se passe l'import ?

1. CSV du fournisseur de donnée
2. Fichier de configuration pour mapper les colonnes du CSV avec les noms des champs définis dans la carto nationale
3. Import

## Questions en suspens

Si un lieu offre plusieurs services, comment avoir des public cibles/conditions d'accès/tarifs spécifiques au service ?

# Exemple complet

1. Fichier csv

|Nom de la structure|Typologie|Adresse complète|Téléphone|horaires téléphone|Courriel|Site web|Horaires d'ouverture de la structure|Publics spécifiques|Accès aux services|Type d'accompagnement|
|-|-|-|-|-|-|-|-|-|-|-|
|Bibliothèque municipale de Castelculier|bibliothèque|5 Avenue de la République 38000 Grenoble|0102030405|Seulement l'après-midi|exemple@email.fr|https://societenumerique.gouv.fr/|du lundi au vendredi de 10h à 18h|Tout public, Allocataires CAF|inscriptions obligatoires|Individuel, Collectif|

2. Fichier de mapping

|champ du csv|champ du modèle de donnée générique|
|-|-|
|Nom de la structure|name|
|Typologie|type|
|Adresse complète|address_raw --> address fields|
|Téléphone|contact_phone_raw --> contact_phone|
|horaires téléphone|contact_phone_details|
|Courriel|contact_email|
|Site web|contact_website|
|Horaires d'ouverture de la structure|opening_hours_raw --> opening_hours_osm_format|
|Publics spécifiques|target_audience_raw --> target_audience|
|Accès aux services|support_access|
|Type d'accompagnement|support_mode|

# Aller plus loin

Voir [aidants_connect_carto/apps/core/documentation/README.md](https://github.com/betagouv/Aidants_Connect_Carto/blob/master/aidants_connect_carto/apps/core/documentation/README.md)