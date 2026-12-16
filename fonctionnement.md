# Comment ça marche

[← Retour au sommaire](Home)

## Les trois conteneurs

| Conteneur | Port | Rôle |
|---|---|---|
| `elasticsearch` | 9200 | La base de données : garde les mesures dans l'index `waterbody_stats` |
| `kibana` | 5601 | L'interface pour explorer les données et tracer des courbes |
| `app` | 5000 | Notre API Flask, construite avec le `Dockerfile` |

Entre conteneurs, l'API joint Elasticsearch à l'adresse `http://elasticsearch:9200` (le nom du service).
Depuis le PC, c'est `http://localhost:9200`. C'est pourquoi l'adresse est réglable avec la variable `ES_URL`.

## Le chemin d'une mesure

1. `ingestion.py` boucle sur chaque mois de 2022 à 2024.
2. Pour chaque mois, `sentinel.py` demande un token à Copernicus, puis appelle la **Statistical API** de Sentinel Hub
   avec le polygone du lac et un petit programme, l'**evalscript**.
3. L'evalscript tourne sur les serveurs de Sentinel Hub, pour chaque pixel, et renvoie la part d'eau tous les 10 jours.
4. `sentinel.py` transforme cette part d'eau en hectares.
5. `es_client.py` range la mesure dans Elasticsearch. Son identifiant est `lac_date`,
   donc relancer l'ingestion ne crée pas de doublon.

## La méthode de mesure

**L'indice de l'eau (NDWI).** Pour chaque pixel : NDWI = (B03 − B08) / (B03 + B08),
avec B03 la bande verte et B08 le proche infrarouge. L'eau renvoie du vert mais absorbe l'infrarouge,
donc son NDWI est positif.

**Le seuil.** Un pixel est de l'eau si NDWI > 0. Le cours proposait 0,2, mais ce seuil ratait
une partie de l'eau du lac Mead. Le seuil est la constante `SEUIL_NDWI` en haut de `sentinel.py`.

**Les nuages.** La couche SCL classe chaque pixel. On garde seulement les classes 4 (végétation),
5 (sol nu), 6 (eau) et 7 (non classé). Le guide oubliait la classe 6 : sans elle, le lac lui-même serait ignoré.

**La surface.** La Statistical API ne donne pas de somme, seulement la moyenne des pixels.
Comme chaque pixel vaut 0 (pas d'eau) ou 1 (eau), la moyenne est la part d'eau.
Donc : **surface d'eau = moyenne × surface du polygone**. La surface du polygone est calculée
dans `sentinel.py` avec la formule du lacet.

**La visibilité.** Si moins de 60 % de la zone est visible (trop de nuages), la période est ignorée
(constante `VISIBILITE_MIN`).

**Le GeoJSON.** Les points s'écrivent `[longitude, latitude]`, dans cet ordre.

## L'index `waterbody_stats`

Un document = une mesure d'un lac à une date.

| Champ | Type | Exemple |
|---|---|---|
| `waterbody_id` | keyword | `lake_mead` |
| `name` | text | `Lake Mead` |
| `timestamp` | date | `2024-07-11` |
| `surface_area_hectares` | float | surface d'eau mesurée |
| `geometry` | geo_shape | polygone GeoJSON du lac |
