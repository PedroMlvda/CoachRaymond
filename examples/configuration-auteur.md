# Architecture de référence de l'auteur

Cette architecture fonctionnelle illustre le premier environnement de validation retenu par l'auteur du projet. Elle ne contient ni données d'athlète, ni comptes, ni paramètres privés.

## CoachRaymond au centre

```mermaid
flowchart LR
    subgraph INPUT["Données et contexte"]
        direction TB
        ATH["Athlète<br/>Objectifs · disponibilités · ressenti"]
        GAR["Garmin Connect<br/>Activités · sommeil · HRV · FC"]
        INT["Intervals.icu<br/>Historique · courbes de puissance · charge"]
        METH["Base méthodologique<br/>Principes scientifiques · règles"]
    end

    CR["CoachRaymond<br/>Analyse et décision<br/>Planification adaptative"]

    subgraph OUTPUT["Plan et exécution"]
        direction TB
        VALID["Validation de l'athlète"]
        CAL["Intervals.icu<br/>Calendrier et séances structurées"]
        ZW["Zwift<br/>Entraînement indoor"]
        OUT["Compteur Garmin<br/>Entraînement outdoor"]
    end

    ATH -->|"Objectifs et retours"| CR
    GAR -->|"Données sportives"| CR
    INT -->|"Indicateurs et historique"| CR
    METH -->|"Méthodes de coaching"| CR
    CR -->|"Plan et séances proposés"| VALID
    VALID -->|"Plan approuvé"| CAL
    CAL -->|"Si synchronisation ou export disponible"| ZW
    CAL -->|"Si synchronisation ou export disponible"| OUT

    classDef coach fill:#0D5E9B,stroke:#094875,color:#fff,stroke-width:3px
    class CR coach
```

CoachRaymond ne remplace ni les capteurs, ni les plateformes d'analyse ou d'entraînement. Il orchestre les données et le raisonnement pour construire une stratégie, prescrire des séances et adapter celle-ci en fonction du réalisé.

## Rôle de chaque composant

| Composant | Rôle dans l'architecture |
|---|---|
| Athlète | Définit ses objectifs, communique ses disponibilités et son ressenti, valide les propositions. |
| Garmin Connect | Collecte les activités indoor et outdoor et, lorsque disponibles, les données de récupération (sommeil, HRV, fréquence cardiaque). |
| Intervals.icu — analyse | Centralise l'historique exploitable, les courbes de puissance, les indicateurs de charge et le suivi de performance. |
| CoachRaymond | Croise les données, le contexte et la méthodologie ; définit les phases, construit les séances, analyse le réalisé et propose les adaptations. |
| Intervals.icu — planification | Calendrier de référence pour les séances approuvées et leur diffusion lorsque les intégrations le permettent. |
| Zwift et home-trainer connecté (par exemple Wahoo) | Exécutent les séances indoor, principalement structurées en puissance lorsque le matériel le permet. |
| Compteur et capteurs Garmin | Guident les séances outdoor et enregistrent les données de terrain, notamment FC, puissance et cadence. |
| TrainerRoad | Solution complémentaire de séances structurées, selon les possibilités d'intégration. |

## Boucle de suivi

1. Les équipements enregistrent l'activité réalisée ; les plateformes synchronisent les données selon les intégrations disponibles.
2. CoachRaymond lit et rapproche les activités, le calendrier, les données de récupération et le ressenti.
3. Il compare le prévu au réalisé et propose des séances ou une adaptation du plan en expliquant ses décisions.
4. L'athlète valide les changements avant leur diffusion vers le calendrier ou les plateformes de pratique.
5. Les nouvelles activités alimentent le prochain bilan : la boucle recommence, sans rattrapage mécanique du volume manqué.

Ce schéma décrit le flux fonctionnel cible ; il ne signifie pas que les API, exports ou écritures sont déjà opérationnels. Les autres utilisateurs peuvent substituer leurs fournisseurs via le [contrat commun](../docs/architecture.md). Les profils, données réelles et réglages restent dans l'environnement privé de chaque utilisateur.
