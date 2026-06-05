#  Ibtissam Maps App

Une application Android moderne et esthétique développée dans le cadre du Lab 11, intégrant le SDK Google Maps et la gestion de la géolocalisation en temps réel. 

##  Fonctionnalités
- **Google Maps Intégrée** : Affichage d'une carte interactive via `SupportMapFragment`.
- **Interface Premium** : Design soigné avec une charte graphique personnalisée, utilisation de `CardView` et de bordures arrondies.
- **Gestion des Permissions (Runtime)** : Demande dynamique de la permission `ACCESS_FINE_LOCATION` au démarrage.
- **Suivi de Localisation Fluide** : Écoute des changements de position via `LocationManager.NETWORK_PROVIDER`. Le marqueur personnalisé se déplace et la caméra effectue un zoom dynamique (`animateCamera`) sans saturer la carte de marqueurs.
- **Sécurité et Alertes** : Boîte de dialogue intégrée alertant l'utilisateur si les services de localisation (GPS/Réseau) sont désactivés, avec redirection directe vers les paramètres du téléphone.

## Réalisé par Ibtissam EL BEKKALI
