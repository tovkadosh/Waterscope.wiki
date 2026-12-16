# Installation et lancement

[← Retour au sommaire](Home)

## Ce qu'il faut avant

- **Docker Desktop**, ouvert (l'icône de la baleine doit être verte).
- **Git Bash** (installé avec Git pour Windows).
- **Python 3**.
- Un compte **Copernicus Data Space** avec un `client_id` et un `client_secret`
  (Dashboard Copernicus > User settings > OAuth clients).

## 1. Récupérer le projet

```
git clone https://github.com/tovkadosh/Waterscope.git
cd Waterscope
```

## 2. Mettre en place l'environnement (Git Bash)

```
bash setup.sh
```

Le script télécharge et lance Elasticsearch (port 9200) et Kibana (port 5601),
attend qu'Elasticsearch réponde, crée l'environnement Python `.venv` et installe les bibliothèques.
Il crée aussi un fichier `.env` vide.

⚠️ Lancer ce script dans **Git Bash**, pas avec `bash` dans PowerShell (voir [Problèmes fréquents](depannage)).

## 3. Mettre ses identifiants dans `.env`

Ouvrir `.env` et remplir :

```
SH_CLIENT_ID=ton_client_id
SH_CLIENT_SECRET=ton_client_secret
```

Ce fichier est dans le `.gitignore` : il n'est jamais envoyé sur GitHub.

## 4. Lancer le projet (PowerShell, dans le dossier du projet)

| Étape | Commande | Ce qu'on doit voir |
|---|---|---|
| Vérifier Elasticsearch | `.venv\Scripts\python es_client.py` | « Santé du cluster : green » ou « yellow », puis créé / modifié / supprimé |
| Remplir la base | `.venv\Scripts\python ingestion.py` | une ligne de log par mesure, puis « Terminé : 86 mesures » (quelques minutes) |
| Lancer l'API | `docker compose up -d --build` | l'API répond sur http://localhost:5000/api/waterbodies |
| Lancer les tests | `.venv\Scripts\python -m pytest` | `9 passed` |
| Préparer Kibana | `.venv\Scripts\python kibana_setup.py` | « Data view waterbody_stats prete dans Kibana. » |
| Lancer le dashboard | `.venv\Scripts\streamlit run dashboard.py` | le navigateur s'ouvre sur http://localhost:8501 |

## 5. Arrêter

```
docker compose down
```

Les données restent dans le volume Docker `es_data` : on les retrouve au prochain lancement.
