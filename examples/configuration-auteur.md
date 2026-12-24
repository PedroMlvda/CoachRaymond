# Architecture de référence de l'auteur

Cette architecture fonctionnelle illustre le premier environnement de validation retenu par l'auteur du projet. Elle ne contient ni données d'athlète, ni comptes, ni paramètres privés.

## Garmin Connect : référentiel maître de l'athlète

Garmin Connect constitue la source de vérité de référence pour l'ensemble des données de l'athlète : entraînements réalisés (y compris les activités indoor synchronisées), poids, fréquence cardiaque, sommeil, HRV, données de récupération et autres mesures sportives disponibles. Intervals.icu fournit une analyse secondaire et un calendrier de séances à venir ; ce rôle ne lui confère pas d'autorité sur les données maîtres de Garmin. Les données que Garmin ne peut techniquement pas héberger, par exemple certains objectifs et décisions de coaching, doivent être conservées dans un référentiel externe complémentaire explicitement choisi. CoachRaymond n'en conserve pas une copie permanente.

## CoachRaymond au centre

```mermaid
flowchart LR
    subgraph INPUT["Données et contexte"]
        direction TB
        ATH["Athlète<br/>Objectifs · disponibilités · ressenti"]
        GAR["Garmin Connect — SOURCE DE VÉRITÉ<br/>Activités · récupération · poids · santé sportive"]
        INT["Intervals.icu — analyse dérivée<br/>Courbes de puissance · charge"]
        METH["Base méthodologique<br/>Études · modèles d'entraînement · règles de décision"]
    end

    CR["CoachRaymond<br/>Analyse et décision<br/>Pas de stockage durable des données athlète"]

    subgraph OUTPUT["Plan et exécution"]
        direction TB
        VALID["Validation de l'athlète"]
        CAL["Intervals.icu<br/>Calendrier et séances structurées"]
        ZW["Zwift<br/>Entraînement indoor"]
        OUT["Compteur Garmin<br/>Entraînement outdoor"]
    end

    GAR -->|"Synchronisation des activités"| INT
    ATH -->|"Objectifs et retours"| CR
    GAR -->|"Données de référence à la demande"| CR
    INT -->|"Indicateurs complémentaires"| CR
    METH -->|"Méthodes de coaching"| CR
    CR -->|"Plan et séances proposés"| VALID
    VALID -->|"Plan approuvé"| CAL
    CAL -->|"Si synchronisation ou export disponible"| ZW
    CAL -->|"Si synchronisation ou export disponible"| OUT

    classDef master fill:#23683A,stroke:#174A28,color:#fff,stroke-width:3px
    classDef coach fill:#0D5E9B,stroke:#094875,color:#fff,stroke-width:3px
    class GAR master
    class CR coach
```

CoachRaymond ne remplace ni les capteurs, ni les plateformes d'analyse ou d'entraînement. Il orchestre les données et le raisonnement pour construire une stratégie, prescrire des séances et adapter celle-ci en fonction du réalisé.

## Rôle de chaque composant

| Composant | Rôle dans l'architecture |
|---|---|
| Athlète | Définit ses objectifs, communique ses disponibilités et son ressenti, valide les propositions. |
| Garmin Connect | **Référentiel maître** : activités indoor et outdoor, données de récupération (sommeil, HRV, fréquence cardiaque), poids et autres mesures sportives disponibles. |
| Intervals.icu — analyse | Exploite les données de Garmin et calcule les courbes de puissance, les indicateurs de charge et le suivi de performance ; il ne remplace pas Garmin comme source de vérité des données de l'athlète. |
| Base méthodologique | Études, approches pyramidale/polarisée/seuil/endurance, périodisation, physiologie, récupération, règles de décision et niveau de preuve. Raymond choisit sa stratégie après l'audit ; voir [approches d'entraînement](../docs/approches-entrainement.md). |
| CoachRaymond | Consulte les référentiels externes à la demande ; croise données, contexte et méthodologie, définit les phases, propose les séances et les adaptations. Ne conserve pas de base de données athlète durable. |
| Intervals.icu — planification | Référentiel externe des séances planifiées approuvées et de leur diffusion lorsque les intégrations le permettent ; distinct du référentiel maître des activités réalisées. |
| Zwift et home-trainer connecté (par exemple Wahoo) | Exécutent les séances indoor, principalement structurées en puissance lorsque le matériel le permet. |
| Compteur et capteurs Garmin | Guident les séances outdoor et enregistrent les données de terrain, notamment FC, puissance et cadence. |
| TrainerRoad | Solution complémentaire de séances structurées, selon les possibilités d'intégration. |

## Boucle de suivi

1. Les équipements enregistrent l'activité réalisée ; les données remontent dans Garmin Connect, puis vers les outils secondaires selon les synchronisations disponibles.
2. CoachRaymond relit Garmin comme référentiel maître, puis rapproche les activités, le calendrier, les données de récupération, les métriques secondaires et le ressenti.
3. Il compare le prévu au réalisé et propose des séances ou une adaptation du plan en expliquant ses décisions.
4. L'athlète valide les changements avant leur diffusion vers le calendrier ou les plateformes de pratique.
5. Les nouvelles activités alimentent le prochain bilan depuis Garmin ; l'agent n'a pas besoin de maintenir un historique interne. La boucle recommence, sans rattrapage mécanique du volume manqué.

Ce schéma décrit le flux fonctionnel cible ; il ne signifie pas que les API, exports ou écritures sont déjà opérationnels. Les autres utilisateurs peuvent substituer leurs fournisseurs via le [contrat commun](../docs/architecture.md). Les profils, données réelles et réglages restent dans l'environnement privé de chaque utilisateur.
