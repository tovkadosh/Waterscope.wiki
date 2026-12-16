# Problèmes fréquents

[← Retour au sommaire](Home)

| Problème | Cause | Solution |
|---|---|---|
| `setup.sh` échoue : « docker: command not found » | Lancé avec `bash` dans PowerShell, qui ouvre WSL, où Docker n'est pas installé | Lancer `bash setup.sh` dans **Git Bash**, avec Docker Desktop ouvert |
| Le script attend Elasticsearch sans fin | Docker Desktop fermé, ou un autre conteneur occupe le port 9200 | Ouvrir Docker Desktop ; `docker ps -a` puis `docker stop <nom>` sur l'ancien conteneur |
| Le PC rame, Elasticsearch s'arrête | Pas assez de RAM | La mémoire d'Elasticsearch est limitée à 512 Mo dans `compose.yaml` ; fermer les autres programmes ; `docker compose down` après usage |
| Erreur 401 pendant l'ingestion | `.env` vide ou mauvais identifiants | Remplir `SH_CLIENT_ID` et `SH_CLIENT_SECRET` dans `.env` |
| Kibana n'affiche rien | Pas de data view, ou période trop courte | `python kibana_setup.py`, puis période « Last 5 years » |
| L'API dans Docker ne trouve pas Elasticsearch | `localhost` désigne le conteneur lui-même | `compose.yaml` donne `ES_URL=http://elasticsearch:9200` à l'API |
| Le dashboard affiche une erreur de connexion | L'API ne tourne pas | `docker compose up -d --build`, puis vérifier http://localhost:5000/api/waterbodies |
| Le polygone tombe au mauvais endroit | Coordonnées inversées | GeoJSON = `[longitude, latitude]` |
| Peur d'envoyer ses identifiants sur GitHub | — | `.env` est dans le `.gitignore` ; vérifier avec `git ls-files` qu'il n'apparaît pas |
