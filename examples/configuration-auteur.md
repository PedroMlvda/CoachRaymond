# Architecture de référence de l'auteur

Cette architecture fonctionnelle illustre le premier environnement de validation retenu par l'auteur du projet. Elle ne contient ni données d'athlète, ni comptes, ni paramètres privés.

- Garmin Connect : collecte des activités et suivi de récupération.
- Intervals.icu : historique, analyses et calendrier.
- Zwift : exécution des séances indoor sur home-trainer connecté (par exemple Wahoo).
- TrainerRoad : plateforme complémentaire possible.
- Outdoor : compteur et capteurs de puissance et de fréquence cardiaque.

```mermaid
flowchart TD
    A[Zwift et home-trainer] --> B[Garmin Connect]
    C[Compteur et montre] --> B
    B --> D[Intervals.icu]
    B --> E[CoachRaymond]
    D --> E
    E --> F[Plan proposé et validation]
    F --> G[Séances indoor et outdoor]
```

Les flèches représentent le flux fonctionnel cible ; les accès directs de CoachRaymond, exports et écritures restent à vérifier. Les autres utilisateurs peuvent substituer leurs fournisseurs via le [contrat commun](../docs/architecture.md). Les profils, données réelles et réglages restent dans l'environnement privé de chaque utilisateur.
