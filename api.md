# L'API

[← Retour au sommaire](Home)

L'API Flask (`api.py`) tourne sur http://localhost:5000. Elle lit seulement Elasticsearch,
sauf la route d'ajout d'un lac qui lance une ingestion Sentinel Hub.
On peut tester chaque route `GET` en collant l'adresse dans un navigateur.

| Question | Route | Exemple |
|---|---|---|
| Liste des lacs | `GET /api/waterbodies` | http://localhost:5000/api/waterbodies |
| Fiche d'un lac | `GET /api/waterbodies/<id>` | http://localhost:5000/api/waterbodies/lake_mead |
| Q1 Série temporelle | `GET /api/waterbodies/<id>/surface-area?start=&end=` | http://localhost:5000/api/waterbodies/lake_mead/surface-area?start=2023-01-01&end=2024-12-31 |
| Q2 Dernière mesure vs moyenne du même mois | `GET /api/waterbodies/<id>/vs-historical` | http://localhost:5000/api/waterbodies/lake_mead/vs-historical |
| Q3 Risque de sécheresse | `GET /api/analytics/drought-risk?threshold=&months=` | http://localhost:5000/api/analytics/drought-risk?threshold=40&months=12 |
| Q4 Changement rapide | `GET /api/analytics/rapid-change?threshold=&days=` | http://localhost:5000/api/analytics/rapid-change?threshold=25&days=30 |
| Q5 Cycle saisonnier | `GET /api/waterbodies/<id>/seasonal-cycle` | http://localhost:5000/api/waterbodies/lake_mead/seasonal-cycle |
| Q8 Anomalies (avancée) | `GET /api/analytics/anomalies?z=` | http://localhost:5000/api/analytics/anomalies?z=2 |
| Ajouter un lac | `POST /api/waterbodies` | voir ci-dessous |

## Ce que calcule chaque question

- **Q1** : toutes les mesures du lac entre deux dates, de la plus ancienne à la plus récente.
- **Q2** : l'écart en % entre la dernière mesure et la moyenne des mesures du même mois les autres années.
- **Q3** : pour chaque lac, la variation en % entre la surface moyenne d'il y a N mois et celle du dernier mois.
  Le lac est « en risque » si la baisse dépasse le seuil. Calcul fait par Elasticsearch
  (agrégations `date_range` et `bucket_script`).
- **Q4** : les variations de plus de X % entre deux mesures séparées de moins de N jours.
- **Q5** : la surface moyenne de chaque mois de l'année (janvier à décembre).
- **Q8** : les mesures dont le z-score = (valeur − moyenne du mois) / écart-type dépasse z.
  Il faut au moins 3 mesures du même mois. C'est une méthode statistique simple, pas un modèle d'apprentissage.

## Ajouter un lac (PowerShell)

```
$lac = @{
  id = "lac_exemple"; name = "Lac exemple"; annee_debut = 2024; annee_fin = 2024
  geometry = @{ type = "Polygon"; coordinates = @(,@(@(2.0,48.0),@(2.1,48.0),@(2.1,48.1),@(2.0,48.0))) }
} | ConvertTo-Json -Depth 6
Invoke-RestMethod -Method Post -Uri http://localhost:5000/api/waterbodies -ContentType "application/json" -Body $lac
```

La réponse arrive quand l'ingestion est finie (quelques minutes). Coordonnées en `[longitude, latitude]`.

## Les tests

`tests/test_api.py` contient 9 tests. Ils remplacent Elasticsearch par une fausse classe
(`monkeypatch`), donc ils marchent sans base de données : `.venv\Scripts\python -m pytest`.
