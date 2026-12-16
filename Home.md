# Wiki WaterScope

WaterScope mesure l'évolution de la surface d'eau d'un lac à partir des images du satellite Sentinel-2.
Exemple traité : le lac Mead (États-Unis), de 2022 à 2024, soit 86 mesures.

Projet IA – IPSA Bachelor 3 – semestre 3 – encadrant : Othmane Ansari.

## Sommaire

1. [Installation et lancement](installation) : de zéro jusqu'au dashboard
2. [Comment ça marche](fonctionnement) : l'architecture et la méthode de mesure
3. [L'API](api) : toutes les routes, avec un exemple pour chacune
4. [Kibana et le dashboard](kibana-dashboard) : voir les données
5. [Problèmes fréquents](depannage) : les erreurs que j'ai rencontrées et leur solution

## En une image

```
Sentinel Hub  --->  ingestion.py  --->  Elasticsearch  --->  api.py (Flask)  --->  dashboard.py (Streamlit)
 (satellite)        (sentinel.py)       (waterbody_stats)          |
                                              |                    +--> tests Pytest (faux Elasticsearch)
                                              +--> Kibana (courbe)
```

On ne stocke aucune image : Sentinel Hub calcule l'indice de l'eau (NDWI) sur ses serveurs
et nous renvoie seulement des statistiques, que l'on garde dans Elasticsearch.

## Les fichiers du dépôt

| Fichier | Rôle |
|---|---|
| `setup.sh` | Met en place l'environnement : Docker, Elasticsearch, Kibana, venv Python |
| `compose.yaml` | Les 3 conteneurs : Elasticsearch, Kibana, l'API |
| `Dockerfile` | Construit le conteneur de l'API |
| `es_client.py` | Santé du cluster, création de l'index `waterbody_stats`, CRUD |
| `sentinel.py` | Token Copernicus, evalscript NDWI, appel à la Statistical API |
| `ingestion.py` | Boucle sur les mois de 2022 à 2024 pour le lac Mead, avec logs |
| `api.py` | API Flask : questions 1 à 5 et 8 (lit seulement Elasticsearch) |
| `dashboard.py` | Dashboard Streamlit : carte, chiffres clés, courbe, onglets |
| `kibana_setup.py` | Crée la data view `waterbody_stats` dans Kibana |
| `tests/test_api.py` | 9 tests Pytest de l'API avec un faux Elasticsearch |
