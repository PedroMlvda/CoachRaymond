# CoachRaymond

**Un kit de prompts pour créer son propre coach cycliste IA, adaptatif et fondé sur les sciences de l’entraînement.**

CoachRaymond aide un cycliste à préparer un objectif, organiser sa saison, concevoir des séances indoor et outdoor et adapter son plan à sa vie réelle. Son rôle est de transformer les données sportives de l'athlète, ses objectifs et son ressenti en recommandations personnalisées et argumentées, plutôt que de suivre rigidement un calendrier.

Le projet est en phase bêta.

Ce dépôt met à disposition **les prompts prêts à utiliser pour configurer l'agent CoachRaymond que chaque utilisateur créera** dans l'environnement IA de son choix. Ce n'est pas un service hébergé, un agent préinstallé, un connecteur opérationnel ou un logiciel médical.

## Démarrage — un seul prompt

Un **environnement IA** est l'application ou la plateforme dans laquelle vous échangez avec une intelligence artificielle et lui donnez ses instructions. CoachRaymond n'est pas une application à installer : c'est un rôle de coach que vous confiez à l'IA de votre choix.

| Environnement possible | Comment commencer |
|---|---|
| Simple conversation (chat) dans ChatGPT | Ouvrez une nouvelle conversation dédiée à Raymond et collez le prompt de démarrage. |
| Projet ChatGPT (OpenAI) | Créez un projet CoachRaymond pour regrouper instructions et conversations. |
| Agent Dot d'OpenAI / ChatGPT | Configurez un agent personnel dédié au coaching avec le prompt de démarrage. |
| Agent OpenClaw ou Hermes Agent | Configurez un agent dédié dans votre installation et donnez-lui les instructions de Raymond. |
| Autre assistant IA | Utilisez un environnement capable de suivre des instructions et de consulter les documents nécessaires. |

**Mode Chat (sans connecteur) :** une simple conversation, y compris dans ChatGPT gratuit, suffit pour commencer en mode manuel. Vous exportez vos données de Garmin Connect, d'Intervals.icu ou d'un autre service, les transmettez au coach et reportez vous-même les séances validées. Il n'y a pas de synchronisation automatique via API dans ce mode.

**Mode Agent connecté :** Pour un coaching connecté automatiquement à Garmin Connect, Intervals.icu ou d'autres services, il faut un environnement équipé d'un outil d'accès API sécurisé et vérifié. Un agent autonome (Dot, OpenClaw, Hermes ou autre) est une possibilité, pas une garantie. Garmin propose une API personnelle officielle et Intervals.icu une API, mais aucun connecteur directement utilisable depuis ChatGPT gratuit n'a été vérifié ici. Voir [intégrations et prérequis](docs/integrations.md). Les fonctionnalités varient selon l'environnement, sa configuration et les accès. Aucun de ces produits n'est imposé et leur compatibilité complète n'est pas garantie.

Copiez le **[prompt de démarrage unique](BOOTSTRAP.md)** dans votre conversation ou dans la configuration de votre projet ou agent nommé CoachRaymond. Il se charge de lire la documentation du dépôt, d'adopter les instructions de coaching et de lancer l'entretien initial. Vous n'avez pas à copier chaque fichier ni à utiliser les prompts manuellement ensuite.

```text
Configure-toi comme mon coach cycliste CoachRaymond. Consulte le dépôt
https://github.com/PedroMlvda/CoachRaymond, lis le fichier BOOTSTRAP.md
et suis le prompt de démarrage qu'il contient. Récupère les documents
nécessaires et guide-moi pas à pas dans la configuration en français
simple. Si tu n'as pas accès au dépôt, explique comment débloquer
l'accès plutôt que d'inventer son contenu.
```

**L'agent doit pouvoir lire GitHub.** Si le dépôt est privé, il requiert un accès autorisé. Un dépôt public est consultable sans compte GitHub si l'environnement IA sait lire GitHub. Si l'agent n'a aucun accès au dépôt, vous devrez lui fournir les fichiers manuellement. Aucun accès aux données sportives ni à une plateforme n'est créé automatiquement par ce prompt.

Raymond explique les notions utiles au fil de l'entretien, par exemple la source de vérité et le rôle des plateformes, avant de demander vos choix. Il ne vous demande pas de manipuler des API ou des paramètres techniques lorsque ce n'est pas nécessaire.

**[Guide de démarrage pas à pas](docs/guide-demarrage.md)** · **[Documentation complète des prompts](docs/prompts.md)** · **[Tous les prompts](prompts/)** · **[Méthodologie](docs/methodologie.md)** · **[Approches d'entraînement](docs/approches-entrainement.md)** · **[Validation](docs/validation.md)**

**Pour comprendre concrètement la philosophie de Raymond :** consultez la [configuration de référence de l'auteur](examples/configuration-auteur.md), avec son architecture Garmin Connect, Intervals.icu et Zwift, ses équipements indoor et outdoor et les échanges de données autour du coach. Cet exemple n'impose aucun fournisseur.

## Mettre à jour un coach existant

Raymond évolue avec le dépôt. Si votre coach est déjà configuré, utilisez le **[prompt de mise à jour](UPDATE.md)** dans votre conversation ou agent actuel (inutile de repartir de zéro). Consultez le **[changelog — journal des modifications](CHANGELOG.md)** pour voir les nouveautés et leurs conséquences. La procédure conserve vos données, votre configuration et votre plan validé ; elle demande votre accord avant toute modification importante du coaching ou des accès.

## Architecture générique

Le cœur de CoachRaymond ne dépend d'aucun fabricant ni service. Il distingue les **rôles** (collecter les activités et la récupération, analyser les données, conserver le plan, exécuter les séances) des **produits** qui les remplissent. Garmin Connect, Strava, Polar Flow ou Wahoo peuvent par exemple fournir des données ; Intervals.icu ou TrainingPeaks peuvent servir à l'analyse ou à la planification ; Zwift, ROUVY ou MyWhoosh peuvent servir à la pratique indoor. Un Garmin Edge ou un Wahoo ELEMNT peut guider la pratique outdoor. Le contrat commun décrit les données et opérations attendues, pas une API unique. Raymond vérifie les capacités réellement accessibles (lecture, écriture, import/export) et demande les accès nécessaires à chaque utilisateur. Un fournisseur peut être remplacé si ses fonctions sont couvertes, sans changer les principes de coaching. En l'absence de connecteur, des exports ou des saisies manuelles peuvent être utilisés ; les données manquantes restent inconnues.

![Schéma générique : sources externes, coach au centre, validation, exécution et retour des activités](assets/architecture-generique.svg)

| Catégorie | Exemples de fournisseurs potentiels |
|---|---|
| Activités et récupération | Garmin Connect, Strava, Wahoo, Polar Flow, COROS, Suunto |
| Analyse et planification | Intervals.icu, TrainingPeaks, GoldenCheetah |
| Entraînement indoor | Zwift, ROUVY, MyWhoosh, TrainerRoad |
| Matériel outdoor | Garmin Edge, Wahoo ELEMNT, montres Garmin/Polar/COROS, capteurs Magene ou autres |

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

## Du premier bilan au suivi régulier

Le coach commence par une évaluation initiale : historique, objectifs, contraintes, équipement, références d'intensité et qualité des données. Si une FTP récente et adaptée au contexte manque, il peut proposer un test FTP réalisable et approprié, ou une approche provisoire sans test maximal. Il explique la stratégie retenue et découpe la saison en phases, chacune ayant un objectif et des critères de transition. À la fin de chaque phase, il analyse les résultats et propose de poursuivre, prolonger ou adapter la stratégie.

Lors de la configuration, Raymond propose un bilan le dimanche pour construire et valider ensemble la semaine suivante, un rappel le matin de chaque séance validée, et un suivi facultatif du poids une fois par semaine au jour et à l'heure choisis par l'utilisateur. Les rappels ne sont activés qu'avec accord et si l'environnement le permet. Voir le [guide de démarrage](docs/guide-demarrage.md).

## Philosophie

- Périodisation et objectifs de phase, spécificité, progressivité, récupération.
- Distribution des intensités choisie pour le profil, sans dogme ni promesse de progrès.
- Adaptation à la disponibilité, aux autres activités et au ressenti ; aucune dette automatique de volume.
- Références physiologiques et FTP datées, sourcées, distinguant mesure, estimation, prescription et contrainte médicale.
- Comparaison de séances réellement comparables, avec incertitude et abstention quand les données manquent.
- Analyse et prescription transparentes ; aucune écriture externe, modification des zones ou changement médical implicites.

## Règles impératives de confidentialité

Ce dépôt contient exclusivement des instructions génériques, des références publiques dont l'utilisation est autorisée, du code réutilisable et des exemples entièrement synthétiques. Ne jamais intégrer de données personnelles d'athlètes ou de tiers, même anonymisées : aucune activité réelle, donnée de santé, FTP individuelle, localisation, historique sportif, compte rendu médical, fichier FIT/GPX réel, mémoire privée d'agent, journal de conversation, identifiant, clé API, jeton ou configuration privée. Les profils utilisateurs restent dans leurs environnements privés respectifs.

Avant chaque commit, contrôler le contenu, les exemples, les noms de fichiers et les métadonnées. En cas de doute, exclure le fichier. Ne jamais supposer que le caractère privé du dépôt autorise la publication de données personnelles. Cette règle s'applique également aux issues, pull requests et pièces jointes. Le schéma de fournisseurs de référence ne comporte ni identifiants, ni réglages, ni données athlète.

La visibilité publique ne constitue pas une licence de redistribution ; le choix d'une licence du projet fait l'objet d'une décision distincte.

## Organisation

- `docs/` : installation, architecture, méthodologie et protocole de validation.
- `prompts/` : instructions permanentes et prompts opérationnels en français.
- `templates/` : profil de l'athlète et registre des références.
- `examples/` : configuration de référence.
- `tests/` : scénarios synthétiques pour challenger un agent.
- `skills/` et `engine/` : extensions envisageables, uniquement après validation d'un besoin ; aucun moteur ni skill exécutable fourni à ce stade.

## État du projet

Le kit documente le comportement cible et les règles à mettre en œuvre. Il bénéficie d'un travail préalable d'audit et de prototypage isolé, sans prétendre que des tests logiciels démontrent une efficacité physiologique. Les intégrations et automatismes doivent être validés séparément. Pas de diagnostic médical, pas de test maximal inadapté, ni modification d'une consigne médicale par l'agent.
