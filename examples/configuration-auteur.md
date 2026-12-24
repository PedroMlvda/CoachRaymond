# Architecture de référence de l'auteur

Cette architecture fonctionnelle illustre le premier environnement de validation retenu par l'auteur du projet. Elle ne contient ni données d'athlète, ni comptes, ni paramètres privés.

## Garmin Connect : référentiel maître de l'athlète

Garmin Connect constitue la source de vérité de référence pour l'ensemble des données de l'athlète : entraînements réalisés (y compris les activités indoor synchronisées), poids, fréquence cardiaque, sommeil, HRV, données de récupération et autres mesures sportives disponibles. Intervals.icu fournit une analyse secondaire et un calendrier de séances à venir ; ce rôle ne lui confère pas d'autorité sur les données maîtres de Garmin. Les données que Garmin ne peut techniquement pas héberger, par exemple certains objectifs et décisions de coaching, doivent être conservées dans un référentiel externe complémentaire explicitement choisi. CoachRaymond n'en conserve pas une copie permanente.

## CoachRaymond au centre

```mermaid
flowchart LR
    subgraph CAP["Équipements de mesure"]
        direction TB
        K["Wahoo KICKR CORE 2<br/>Puissance · résistance indoor"]
        P["Polar — ceinture cardio<br/>Fréquence cardiaque"]
        M["Magene PES 515<br/>Puissance outdoor"]
        F["Garmin fēnix 8 Pro<br/>Activités · sommeil · HRV · récupération"]
    end
    subgraph PRAT["Plateformes de pratique"]
        direction TB
        Z["Zwift<br/>Indoor · Zwift Cog / Click v2"]
        E["Garmin Edge 1040<br/>Outdoor"]
    end
    G["Garmin Connect<br/>SOURCE DE VÉRITÉ<br/>Activités · récupération · poids"]
    I["Intervals.icu<br/>Analyse et calendrier"]
    CR["CoachRaymond<br/>Analyse · stratégie · adaptation<br/>Sans stockage durable des données athlète"]
    A["Athlète<br/>Objectifs · disponibilité · ressenti"]
    B["Base méthodologique<br/>Études · approches · périodisation"]
    V["Validation de l'athlète"]
    X["Référentiel externe complémentaire<br/>Objectifs · décisions non hébergés dans Garmin"]
    T["TrainerRoad<br/>Plateforme complémentaire"]
    K --> Z
    P --> Z
    P --> E
    M --> E
    F --> G
    Z -->|Activités réalisées| G
    E -->|Activités réalisées| G
    G -->|Activités synchronisées| I
    G -->|Données de référence| CR
    I -->|Analyse et calendrier| CR
    A --> CR
    B --> CR
    CR -->|Plan proposé| V
    V -->|Séances validées| I
    V -.->|Si nécessaire| X
    X -->|Contexte validé| CR
    T -.->|Activités si synchronisées| G
    I -.->|Diffusion si disponible| Z
    I -.->|Diffusion si disponible| E
    classDef master fill:#23683A,stroke:#174A28,color:#fff,stroke-width:3px
    classDef coach fill:#0D5E9B,stroke:#094875,color:#fff,stroke-width:3px
    class G master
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
| Zwift et Wahoo KICKR CORE 2 | Exécutent les séances indoor, principalement structurées en puissance lorsque le matériel le permet. |
| Garmin Edge 1040 et capteurs associés | Guident les séances outdoor et enregistrent les données de terrain, notamment FC, puissance et cadence. |
| TrainerRoad | Solution complémentaire de séances structurées, selon les possibilités d'intégration. |

## Inventaire des équipements et plateformes

| Contexte | Produit | Rôle |
|---|---|---|
| Indoor | Wahoo KICKR CORE 2 | Home-trainer connecté, puissance et résistance. |
| Indoor | Microsoft Surface Laptop (Windows), Zwift, Zwift Cog et Zwift Click v2 | Exécution des séances indoor et commande du changement de vitesse virtuel. |
| Indoor / outdoor | Ceinture cardio Polar (modèle non précisé) | Mesure de la fréquence cardiaque pendant l'effort. |
| Outdoor | Magene PES 515 | Capteur de puissance du vélo de route. |
| Outdoor | Garmin Edge 1040 | Guidage des séances et enregistrement des sorties et des données des capteurs. |
| Quotidien / multisport | Garmin fēnix 8 Pro | Suivi des activités, du sommeil, de la variabilité de la fréquence cardiaque (HRV) et de la récupération. |
| Référentiel maître | Garmin Connect | Centralisation des activités réalisées, mesures de récupération, poids et autres données disponibles. |
| Analyse / calendrier | Intervals.icu | Analyse dérivée (courbes de puissance, charge) et calendrier externe des séances approuvées. |
| Plateforme complémentaire | TrainerRoad | Autre plateforme de séances structurées, selon les possibilités d'intégration. |
| Coaching | CoachRaymond | Analyse, stratégie, planification et adaptation après validation. |

La source de la puissance dépend du contexte (home-trainer Wahoo en indoor, Magene PES 515 en outdoor). Ne pas supposer que leurs mesures ou références sont interchangeables sans vérification. La montre et la ceinture cardio ont des rôles complémentaires ; privilégier les mesures disponibles et de qualité connue. Les connexions exactes et synchronisations doivent être vérifiées dans l'environnement de l'utilisateur.

## Boucle de suivi

1. Les équipements enregistrent l'activité réalisée ; les données remontent dans Garmin Connect, puis vers les outils secondaires selon les synchronisations disponibles.
2. CoachRaymond relit Garmin comme référentiel maître, puis rapproche les activités, le calendrier, les données de récupération, les métriques secondaires et le ressenti.
3. Il compare le prévu au réalisé et propose des séances ou une adaptation du plan en expliquant ses décisions.
4. L'athlète valide les changements avant leur diffusion vers le calendrier ou les plateformes de pratique.
5. Les nouvelles activités alimentent le prochain bilan depuis Garmin ; l'agent n'a pas besoin de maintenir un historique interne. La boucle recommence, sans rattrapage mécanique du volume manqué.

Ce schéma décrit le flux fonctionnel cible ; il ne signifie pas que les API, exports ou écritures sont déjà opérationnels. Les autres utilisateurs peuvent substituer leurs fournisseurs via le [contrat commun](../docs/architecture.md). Les profils, données réelles et réglages restent dans l'environnement privé de chaque utilisateur.
