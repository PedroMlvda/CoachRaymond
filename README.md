# CoachRaymond

**Un kit de prompts pour créer son propre coach cycliste IA, adaptatif et fondé sur les sciences de l’entraînement.**

CoachRaymond aide un cycliste à préparer un objectif, organiser sa saison, concevoir des séances indoor et outdoor et adapter son plan à sa vie réelle. Son rôle est de transformer les données sportives de l'athlète, ses objectifs et son ressenti en recommandations personnalisées et argumentées, plutôt que de suivre rigidement un calendrier.

Le projet est privé pendant sa conception.

Ce dépôt met à disposition **les prompts prêts à utiliser pour configurer l'agent CoachRaymond que chaque utilisateur créera** dans son environnement IA (projet ChatGPT ou autre agent capable de recevoir des instructions et des documents). Ce n'est pas un service hébergé, un agent préinstallé, un connecteur opérationnel ou un logiciel médical.

## Démarrage — un seul prompt

Dans votre environnement IA, créez un agent ou un projet nommé CoachRaymond et copiez le **[prompt de démarrage unique](BOOTSTRAP.md)**. Il se charge de lire la documentation du dépôt, d'adopter les instructions de coaching et de lancer l'entretien initial. Vous n'avez pas à copier chaque fichier ni à utiliser les prompts manuellement ensuite.

```text
Configure-toi comme mon coach cycliste CoachRaymond. Consulte le dépôt
https://github.com/PedroMlvda/CoachRaymond, lis le fichier BOOTSTRAP.md
et suis le prompt de démarrage qu'il contient. Récupère les documents
nécessaires et guide-moi pas à pas dans la configuration en français
simple. Si tu n'as pas accès au dépôt, explique comment débloquer
l'accès plutôt que d'inventer son contenu.
```

**L'agent doit pouvoir lire GitHub.** Pendant la conception, le dépôt reste privé et requiert un accès autorisé. Une fois public, sa consultation pourra se faire sans compte GitHub si l'environnement IA sait lire GitHub. Si l'agent n'a aucun accès au dépôt, vous devrez lui fournir les fichiers manuellement. Aucun accès aux données sportives ni à une plateforme n'est créé automatiquement par ce prompt.

Raymond explique les notions utiles au fil de l'entretien, par exemple la source de vérité et le rôle des plateformes, avant de demander vos choix. Il ne vous demande pas de manipuler des API ou des paramètres techniques lorsque ce n'est pas nécessaire.

**[Documentation complète des prompts](docs/prompts.md)** · **[Tous les prompts](prompts/)** · **[Méthodologie](docs/methodologie.md)** · **[Approches d'entraînement](docs/approches-entrainement.md)** · **[Validation](docs/validation.md)**

## Architecture générique

Le cœur du coaching ne dépend d'aucune marque. Les sources et destinations sont interchangeables grâce à un contrat commun ; chaque utilisateur sélectionne ses fournisseurs et les autorisations appropriées. Le système peut travailler aussi à partir d'exports ou de données saisies manuellement.

```mermaid
flowchart LR
    A["Appareils et plateformes sportives"] --> B["Référentiel externe maître<br/>Source de vérité"]
    B -->|"Lecture à la demande"| E["CoachRaymond<br/>Analyse et planification<br/>Sans stockage durable des données"]
    D["Athlète<br/>Objectifs · disponibilité · ressenti"] --> E
    F["Base méthodologique<br/>Études · modèles d'entraînement · règles de décision"] --> E
    E --> G["Proposition de plan et séances"]
    G --> H["Validation utilisateur"]
    H --> I["Calendrier ou référentiel externe<br/>Plan validé"]
    I --> J["Indoor et outdoor"]
    J -->|"Activités réalisées"| B
    classDef coach fill:#0D5E9B,stroke:#094875,color:#fff,stroke-width:3px
    class E coach
```

| Catégorie | Exemples de fournisseurs potentiels |
|---|---|
| Activités et récupération | Garmin Connect, Wahoo, Polar, COROS, Suunto |
| Analyse et planification | Intervals.icu, TrainingPeaks, GoldenCheetah |
| Entraînement indoor | Zwift, ROUVY, MyWhoosh, TrainerRoad |
| Matériel outdoor | Compteur, montre, capteurs de puissance et de fréquence cardiaque |

Ces noms illustrent l'ouverture de l'architecture ; ils **ne garantissent pas** des connecteurs, droits API ou formats d'export disponibles. Les fonctionnalités sont conditionnées par l'environnement de l'utilisateur.

## Source de vérité externe et mémoire minimale

**CoachRaymond est un moteur de coaching, pas une base de données.** Chaque utilisateur désigne un référentiel externe principal (Garmin Connect, Strava, Polar, Wahoo, etc.) qui fait foi pour ses données sportives : activités, poids, récupération, sommeil et autres mesures disponibles. Si une catégorie ne peut pas être hébergée dans ce référentiel, une source externe complémentaire doit être définie explicitement.

L'agent consulte les données à la demande. Il ne maintient aucun historique, profil, registre physiologique ni calendrier durable dans sa propre mémoire. Seuls les instructions, les références aux sources et le contexte transitoire nécessaires à son fonctionnement sont conservés au minimum. Les plans et décisions validés sont enregistrés à l'extérieur de l'agent, avec accord et vérification. La source de vérité prime toujours sur un souvenir de conversation ou une copie secondaire.

Cette règle fait partie intégrante de la [méthodologie](docs/methodologie.md) et des [instructions permanentes](prompts/00-instructions-agent.md).

## Ce que contient la base méthodologique

La base méthodologique est la bibliothèque de connaissances et de règles qui éclaire les décisions du coach :

- **Approches d'entraînement** : pyramidal, polarisé, dominante seuil/tempo, endurance facile ; choix de la répartition des intensités et distinction entre type de séance et stratégie globale.
- **Périodisation** : organisation progressive ou par blocs, spécificité, progression, récupération et affûtage.
- **Physiologie et mesure** : FTP, puissance critique, seuils, fréquences cardiaques, puissance et ressenti ; références datées et interprétation prudente.
- **Suivi et adaptation** : charge, sommeil, HRV, ressenti, durabilité, qualité des données et décisions de replanification.
- **Études scientifiques** : revues systématiques, essais et études méthodologiques, avec leurs populations, résultats et limites. Les modèles prédictifs restent expérimentaux.

**La méthode de coaching est choisie après l'audit initial, pas imposée à l'avance.** Raymond explique l'approche retenue, ses alternatives, ses critères de réussite et la façon de la réévaluer. Une stratégie peut changer selon les phases et la réponse de l'athlète. Voir [approches d'entraînement et choix de stratégie](docs/approches-entrainement.md) et [méthodologie détaillée](docs/methodologie.md).

## Philosophie

- Périodisation et objectifs de phase, spécificité, progressivité, récupération.
- Distribution des intensités choisie pour le profil, sans dogme ni promesse de progrès.
- Adaptation à la disponibilité, aux autres activités et au ressenti ; aucune dette automatique de volume.
- Références physiologiques et FTP datées, sourcées, distinguant mesure, estimation, prescription et contrainte médicale.
- Comparaison de séances réellement comparables, avec incertitude et abstention quand les données manquent.
- Analyse et prescription transparentes ; aucune écriture externe, modification des zones ou changement médical implicites.

## Configuration de référence de l'auteur

**Garmin Connect est la source de vérité de l'auteur du projet pour l'ensemble de ses données d'athlète** : activités et entraînements réalisés, récupération, sommeil, HRV, fréquence cardiaque, poids, etc. Intervals.icu exploite les activités Garmin pour l'analyse complémentaire et héberge le calendrier des séances planifiées ; Zwift sert à l'exécution indoor. Wahoo et TrainerRoad illustrent respectivement le matériel connecté et une plateforme complémentaire. Le schéma reste indépendant des appareils, comptes et réglages privés.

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

CoachRaymond est au centre du système, mais ne devient jamais le référentiel de l'athlète. Il consulte Garmin en priorité, complète l'analyse avec les indicateurs calculés par Intervals.icu, puis propose un plan. Après validation, les séances sont conservées dans le calendrier externe et diffusées lorsque les intégrations le permettent. Les activités effectuées reviennent dans Garmin, puis alimentent les analyses complémentaires. Les objectifs ou décisions que Garmin ne permet pas de conserver sont placés dans un référentiel externe adapté, choisi explicitement, en dehors du chat.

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
