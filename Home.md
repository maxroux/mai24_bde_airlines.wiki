Welcome to the mai24_bde_airlines wiki!

# Étape 1 : Acquisition de données

## Sources:
| API name                  | API Route                                                                                                      | Commentaire                                                                                                             | Lien documentation |
|---------------------------|---------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|---------------------|
| Flight Schedules          | GET /operations/schedules/{origin}/{destination}/{fromDateTime}[?directFlights=true]                          | Utile pour suivre tous les vols programmés (horaires et des itinéraires de vol)                | [Lien](https://developer.lufthansa.com/docs/read/api_details/operations/Flight_Schedules) |
| Flight Status             | GET /operations/flightstatus/{flightNumber}/{date}                                                            | Suivi en temps réel des vols spécifiques par numéro de vol + maj de statut et des retards   | [Lien](https://developer.lufthansa.com/docs/read/api_details/operations/Flight_Status) |
| Reference Data            | GET /references/{type} (airports, airlines, cities, countries etc)                                          | Données statiques sur les aéroports, les compagnies aériennes etc                             | [Lien](https://developer.lufthansa.com/docs/read/api_details/reference_data/Airlines) |
| Customer Flight Information| GET /operations/customerflightinformation/{flightNumber}/{date}                                              |Information sur les vols des clients                                           | [Lien](https://developer.lufthansa.com/docs/read/api_details/operations/Customer_Flight_Information) |                                                                             

Stockage temporaire : format JSON ou CSV.

# Étape 2 : Data Architecture 

Idée : 
- 1 base de données relationnelle pour les données fixes (informations sur compagnies, les aéroports) : MySQL ou PostgreSQL. (Prévoir diagramme)
- NoSQL pour les données variables & véloces (statuts des vols) : MongoDB (ou Elasticsearch?)

# Étape 3 : Consommation de la donnée
Idée : un algorithme ML de prédiction de retard des avions.

Sous-étapes: 
- dataprep & data cleaning
- dataset entrainement (assez de données?)
- GridSearch pour le choix de l'algo.
- Mise en place de ML Flow 

# Étape 4 : Déploiement
Idée : FastAPI sous docker  
Facultatif : dashboard Dash ou page web simple avec les petits avions qui bougent en temps réel. 
Stack technique : openstreetmap + Flask SocketIO (temps réel) pour le server web


# Étape 5 : Automatisation et Monitoring
Idée : Automatisation avec Airflow pour l'ingestion + DBT pour le dataprep + Monitoring avec Prometheus et Grafana

# Étape 6 : Soutenance
Idée : Préparation présentation + doc technique
