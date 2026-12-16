# Kibana et le dashboard

[← Retour au sommaire](Home)

## Kibana (http://localhost:5601)

1. Créer la data view : `.venv\Scripts\python kibana_setup.py`.
   Elle dit à Kibana de lire l'index `waterbody_stats`, avec le temps dans le champ `timestamp`.
2. **Voir les mesures** : menu > Discover, choisir la data view `waterbody_stats`.
3. **Choisir la période** : en haut à droite, mettre « Last 5 years ».
   Par défaut Kibana montre les 15 dernières minutes, donc rien.
4. **Tracer la courbe** : Visualize Library > Create visualization > Lens.
   - Abscisse : `timestamp`
   - Ordonnée : médiane de `surface_area_hectares`
   - Type : « Line »
5. **La carte** : menu > Maps, ajouter une couche avec le champ `geometry`.

## Le dashboard Streamlit (http://localhost:8501)

Lancement : `.venv\Scripts\streamlit run dashboard.py` (l'API doit tourner sur le port 5000).
Le dashboard appelle l'API, jamais Elasticsearch directement.

On y trouve :

- une liste déroulante pour choisir le lac ;
- la carte du lac (terre en vert, eau en bleu) ;
- des chiffres clés ;
- la courbe de la surface d'eau dans le temps ;
- quatre onglets : risque de sécheresse (Q3), changements rapides (Q4), cycle saisonnier (Q5), anomalies (Q8).
