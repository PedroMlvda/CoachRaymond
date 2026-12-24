# CoachRaymond

**Un kit de prompts pour créer son propre coach cycliste IA, adaptatif et fondé sur les sciences de l’entraînement.**

CoachRaymond aide un cycliste à préparer un objectif, organiser sa saison, concevoir des séances indoor et outdoor et adapter son plan à sa vie réelle. Son rôle est de transformer les données sportives de l'athlète, ses objectifs et son ressenti en recommandations personnalisées et argumentées, plutôt que de suivre rigidement un calendrier.

Le projet est privé pendant sa conception.

Ce dépôt met à disposition **les prompts prêts à utiliser pour configurer l'agent CoachRaymond que chaque utilisateur créera** dans son environnement IA (projet ChatGPT ou autre agent capable de recevoir des instructions et des documents). Ce n'est pas un service hébergé, un agent préinstallé, un connecteur opérationnel ou un logiciel médical.

## Démarrage

1. Créez un agent ou un projet nommé CoachRaymond.
2. Placez les [instructions permanentes](prompts/00-instructions-agent.md) dans sa configuration.
3. Ajoutez la [méthodologie](docs/methodologie.md), le [contrat des données](docs/architecture.md) et le [modèle de profil](templates/profil-athlete.md) à ses connaissances si la plateforme le permet ; sinon fournissez-les dans la conversation.
4. Lancez le [prompt de configuration initiale](prompts/01-initialisation.md) puis choisissez vos sources et vos objectifs.
5. Utilisez les autres prompts selon les besoins : audit, planification, bilan, séance du jour, analyse et challenge.

**[Documentation complète des prompts](docs/prompts.md)** · **[Tous les prompts](prompts/)** · **[Méthodologie](docs/methodologie.md)** · **[Validation](docs/validation.md)**

## Architecture générique

Le cœur du coaching ne dépend d'aucune marque. Les sources et destinations sont interchangeables grâce à un contrat commun ; chaque utilisateur sélectionne ses fournisseurs et les autorisations appropriées. Le système peut travailler aussi à partir d'exports ou de données saisies manuellement.

```mermaid
flowchart TD
    A[Appareils et plateformes sportives] --> B[Connecteurs ou imports autorisés]
    B --> C[Modèle de données commun et qualité]
    D[Objectifs disponibilité ressenti] --> E[CoachRaymond]
    C --> E
    F[Base scientifique et règles de coaching] --> E
    E --> G[Proposition de plan et séances]
    G --> H[Validation utilisateur]
    H --> I[Export ou connecteur de destination]
    I --> J[Indoor et outdoor]
    J --> A
```

| Catégorie | Exemples de fournisseurs potentiels |
|---|---|
| Activités et récupération | Garmin Connect, Wahoo, Polar, COROS, Suunto |
| Analyse et planification | Intervals.icu, TrainingPeaks, GoldenCheetah |
| Entraînement indoor | Zwift, ROUVY, MyWhoosh, TrainerRoad |
| Matériel outdoor | Compteur, montre, capteurs de puissance et de fréquence cardiaque |

Ces noms illustrent l'ouverture de l'architecture ; ils **ne garantissent pas** des connecteurs, droits API ou formats d'export disponibles. Les fonctionnalités sont conditionnées par l'environnement de l'utilisateur.

## Philosophie

- Périodisation et objectifs de phase, spécificité, progressivité, récupération.
- Distribution des intensités choisie pour le profil, sans dogme ni promesse de progrès.
- Adaptation à la disponibilité, aux autres activités et au ressenti ; aucune dette automatique de volume.
- Références physiologiques et FTP datées, sourcées, distinguant mesure, estimation, prescription et contrainte médicale.
- Comparaison de séances réellement comparables, avec incertitude et abstention quand les données manquent.
- Analyse et prescription transparentes ; aucune écriture externe, modification des zones ou changement médical implicites.

## Configuration de référence de l'auteur

L'auteur du projet retient comme architecture de référence Garmin Connect pour la collecte, Intervals.icu pour l'analyse et la planification, et Zwift pour l'exécution indoor. Wahoo et TrainerRoad illustrent respectivement le matériel connecté et une plateforme complémentaire. Le schéma reste indépendant des appareils, comptes et réglages privés.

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

CoachRaymond est au centre du système : il analyse les activités et l'historique, tient compte des objectifs et du ressenti, puis propose un plan. Après validation, les séances sont destinées au calendrier et aux équipements d'entraînement. Les activités réalisées alimentent à nouveau Garmin Connect et Intervals.icu selon les synchronisations disponibles, fermant la boucle de suivi.

Cette configuration est un **exemple**, pas une dépendance. Voir [l'architecture de référence](examples/configuration-auteur.md). Aucun historique personnel ni résultat de test médical de l'auteur n'est publié dans ce kit.

## Règles impératives de confidentialité

Ce dépôt contient exclusivement des instructions génériques, des références publiques dont l'utilisation est autorisée, du code réutilisable et des exemples entièrement synthétiques. Ne jamais intégrer de données personnelles d'athlètes ou de tiers, même anonymisées : aucune activité réelle, donnée de santé, FTP individuelle, localisation, historique sportif, compte rendu médical, fichier FIT/GPX réel, mémoire privée d'agent, journal de conversation, identifiant, clé API, jeton ou configuration privée. Les profils utilisateurs restent dans leurs environnements privés respectifs.

Avant chaque commit, contrôler le contenu, les exemples, les noms de fichiers et les métadonnées. En cas de doute, exclure le fichier. Ne jamais supposer que le caractère privé du dépôt autorise la publication de données personnelles. Cette règle s'applique également aux issues, pull requests et pièces jointes. Le schéma de fournisseurs de référence ne comporte ni identifiants, ni réglages, ni données athlète.

La mise en public du dépôt et le choix d'une licence de redistribution feront l'objet d'une décision distincte.

## Organisation

- `docs/` : installation, architecture, méthodologie et protocole de validation.
- `prompts/` : instructions permanentes et prompts opérationnels en français.
- `templates/` : profil de l'athlète et registre des références.
- `examples/` : configuration de référence.
- `tests/` : scénarios synthétiques pour challenger un agent.
- `skills/` et `engine/` : extensions envisageables, uniquement après validation d'un besoin ; aucun moteur ni skill exécutable fourni à ce stade.

## État du projet

Le kit documente le comportement cible et les règles à mettre en œuvre. Il bénéficie d'un travail préalable d'audit et de prototypage isolé, sans prétendre que des tests logiciels démontrent une efficacité physiologique. Les intégrations et automatismes doivent être validés séparément. Pas de diagnostic médical, pas de test maximal inadapté, ni modification d'une consigne médicale par l'agent.
