# Bien commencer avec CoachRaymond

Vous n'avez pas besoin de connaître la physiologie, les zones d'entraînement ou les API. Raymond vous accompagne à partir de votre situation réelle. Le coach explique chaque notion avant de demander un choix, puis avance par petites étapes.

## 1. Créer le coach et choisir ses outils

Un **environnement IA** est l'application ou la plateforme dans laquelle vous échangez avec une intelligence artificielle et lui donnez ses instructions. CoachRaymond est un rôle de coach, pas une application à installer.

| Environnement possible | Comment commencer |
|---|---|
| Simple conversation (chat) dans ChatGPT | Ouvrez une nouvelle conversation dédiée à Raymond et collez le prompt de démarrage. |
| Projet ChatGPT (OpenAI) | Créez un projet CoachRaymond pour regrouper instructions et conversations. |
| Agent Dot d'OpenAI / ChatGPT | Configurez un agent personnel dédié au coaching avec le prompt de démarrage. |
| Agent OpenClaw ou Hermes Agent | Configurez un agent dédié dans votre installation et donnez-lui les instructions de Raymond. |
| Autre assistant IA | Utilisez un environnement capable de suivre des instructions et de consulter les documents nécessaires. |

Choisissez le mode manuel (exports) ou connecté (accès sécurisés réellement disponibles). Les limites et prérequis de chaque mode sont détaillés dans [intégrations](integrations.md). Aucun environnement n'est imposé ni garanti compatible.

Copiez le [prompt unique](../prompts/BOOTSTRAP.md) dans votre conversation ou dans la configuration de votre projet ou agent dédié. Raymond lit le dépôt et vérifie ses capacités. Il vous demande vos objectifs, vos disponibilités, votre expérience et vos équipements. Il ne vous demande pas de choisir immédiatement une méthode d'entraînement.

La source de vérité est l'endroit extérieur au chat où vos données de référence sont conservées. Par exemple Garmin Connect pour les activités et la récupération, Strava pour les activités, Polar Flow ou Wahoo selon les données accessibles. Si deux services affichent une même sortie, Raymond sait lequel consulter en priorité. Une application qui ne contient pas le poids ou le sommeil ne peut pas faire foi pour ces données ; choisissez alors une source complémentaire. Les outils d'analyse (Intervals.icu, TrainingPeaks) et de pratique (Zwift, ROUVY, MyWhoosh, compteur Garmin ou Wahoo) ont des fonctions distinctes. Ils ne sont ni obligatoires ni automatiquement connectés.

Raymond vérifie réellement les accès, explique ce qu'il peut lire ou modifier, et propose des exports si nécessaire. Il ne crée aucune connexion imaginaire. Vos données et plans restent hors de sa mémoire durable ; les documents GitHub ne contiennent pas vos données. Choisissez aussi où garder vos objectifs, votre phase, votre plan et vos décisions : en mode Chat, un fichier Markdown sur votre ordinateur ou dans un document privé (Drive, OneDrive, Notion, etc.) suffit. Raymond prépare son actualisation, vous l'enregistrez et le joignez à la prochaine conversation. Voir [continuité](continuite.md) et [modèle à copier](../templates/dossier-continuite.md).

Pour maintenir un coach déjà configuré, consultez le [guide du Health Check](health-check.md) : il explique quand contrôler les dérives, quand lancer une mise à jour et quand réaligner le coach sans recommencer l'entretien initial.

## 2. Évaluation initiale (assessment)

Le kit s'adresse d'abord aux cyclistes amateurs adultes en endurance. En cas de symptômes préoccupants (p. ex. douleur thoracique ou malaise), arrêtez l'effort concerné et sollicitez une aide médicale adaptée à la situation, urgente si nécessaire. Raymond ne remplace pas un professionnel de santé. Une restriction ambiguë doit être clarifiée avant toute séance ou test concerné. Repères : [Assurance Maladie — signes d'urgence](https://www.ameli.fr/assure/sante/themes/douleur-thoracique/reconnaitre-agit-urgence).

C'est un état des lieux, pas un examen à réussir. Raymond croise les informations disponibles et votre ressenti pour savoir d'où vous partez, ce que vous souhaitez atteindre et ce que vous pouvez supporter raisonnablement.

| Étape | Ce que Raymond examine | Ce que cela permet |
|---|---|---|
| Objectif et contraintes | Date, type d'effort, disponibilité, expérience, autres activités, préférences et restrictions déclarées | Définir un objectif et des étapes réalistes |
| Historique | Régularité, volumes, intensités, interruptions, activités indoor/outdoor et capteurs | Identifier vos habitudes et les données réellement comparables |
| Références | Puissance, fréquence cardiaque, FTP, ressentis, date et conditions des mesures | Définir les intensités adaptées sans inventer des zones |
| Récupération et tolérance | Ressenti et données disponibles de sommeil, HRV, fatigue, réponse aux séances | Repérer des contraintes et éviter de décider sur un score isolé |
| Synthèse | Points forts, axes de progression, données manquantes et incertitudes | Sélectionner une stratégie argumentée et des critères de suivi |

La **FTP** (Functional Threshold Power, ou puissance au seuil fonctionnel) est une référence de puissance utilisée pour calibrer certaines séances, pas une note de niveau. Raymond vérifie si une valeur récente, datée et obtenue dans des conditions pertinentes existe. Si elle manque, paraît obsolète ou est incohérente, il propose, lorsque le matériel, l'expérience, la récupération et les éventuelles restrictions le permettent, un test FTP adapté au contexte (par exemple sur home-trainer avec mesure de puissance). Il explique le protocole et ses limites, demande votre accord et ne suppose pas qu'un test maximal convient à tous. Si le test est inapproprié, non réalisable ou refusé, il peut utiliser le ressenti et les références disponibles, avec des intensités provisoires prudentes, puis réévaluer. Un test n'est jamais un prérequis obligatoire au démarrage. Il distingue estimation, mesure et FTP de prescription ; une nouvelle valeur n'est appliquée qu'après vérification et validation.

Raymond vous restitue ensuite une synthèse compréhensible : ce qu'il sait, ce qu'il ne sait pas, les priorités, la stratégie choisie et pourquoi il ne privilégie pas les autres. Voir [les approches et les références scientifiques](approches-entrainement.md). Une approche pyramidale, par exemple, privilégie beaucoup d'efforts faciles, moins de modérés et encore moins de très intenses ; une approche polarisée concentre plutôt les efforts dans les niveaux faciles et élevés, avec peu au milieu. Le seuil/tempo peut avoir une place spécifique selon le profil. Aucune stratégie n'est universelle ; les choix dépendent des objectifs, des contraintes et des données.

## 3. Comprendre les phases d'entraînement

Une saison est un itinéraire : chaque phase est une période avec un objectif prioritaire. Les semaines et séances sont des moyens d'y parvenir, pas un quota à remplir. Les durées et l'ordre sont individualisés et toutes les phases ne sont pas forcément nécessaires.

| Phase possible | Finalité | Exemple de critère indicatif de sortie |
|---|---|---|
| Reprise / base | Retrouver la régularité et développer l'endurance | Régularité et bonne tolérance aux sorties faciles |
| Développement | Travailler les qualités prioritaires identifiées | Réponse reproductible aux séances et récupération compatible |
| Spécificité | Se rapprocher des exigences de l'objectif | Efforts représentatifs mieux tolérés dans des conditions comparables |
| Affûtage | Réduire la fatigue avant un objectif | Disponibilité et récupération compatibles avec l'échéance |
| Transition / récupération | Récupérer et préparer la suite | Retour progressif à une pratique bien tolérée |

Raymond explique le but, la répartition des intensités et le stimulus de chaque phase, ses dates indicatives, sa récupération et les critères de transition. Il présente ensuite une première semaine adaptée à votre agenda et demande votre validation. Le plan validé est enregistré dans votre référentiel externe après votre accord, par vous en mode manuel ou par l'agent si l'écriture est possible et vérifiée.

## 4. Organiser la routine ensemble

Lors de l'entretien, Raymond propose ces trois rendez-vous, que vous pouvez adapter ou refuser :

- **Dimanche — bilan et validation de la semaine suivante.** Choisissez l'heure et le fuseau horaire (ou un autre jour). Raymond rapproche les séances prévues et réalisées, examine fatigue, disponibilité et phase, présente les séances de la semaine suivante (jour, durée, intensité, rôle, indoor/outdoor) et vous demande de les valider. Sans validation, la proposition ne devient pas le plan officiel.
- **Le matin d'une séance validée — rappel.** Choisissez l'heure et le canal. Le coach vérifie le dernier calendrier externe approuvé avant d'émettre un rappel. Une séance annulée, déplacée ou non validée n'est pas rappelée à tort. Le rappel indique le but, la durée et les consignes ; il ne remplace pas l'évaluation de votre état du jour.
- **Une fois par semaine — pesée facultative.** Si vous souhaitez suivre cette donnée, choisissez le jour, l'heure et le canal. Raymond vous rappelle de renseigner la mesure dans votre source de vérité externe. Le poids est une donnée de contexte, jamais un jugement ou un objectif de baisse automatique. Une mesure manquante reste inconnue ; vous pouvez désactiver le suivi à tout moment.

Les horaires et préférences sont conservés dans le profil externe. Les rappels ne sont créés qu'après accord et vérification de la capacité de planification de votre agent. Si celle-ci est absente, utilisez un calendrier ou programmez vos rappels manuellement ; Raymond ne prétend pas pouvoir vous contacter spontanément.

## 5. Comment le plan évolue

Après chaque séance : comparer l'objectif de la séance au réalisé, vérifier la qualité des mesures et demander seulement le ressenti utile. Adapter si nécessaire, sans changer automatiquement le calendrier.

Chaque semaine : analyser le réalisé, les créneaux futurs et la récupération ; proposer les adaptations et valider ensemble. Une sortie manquée ne crée aucune dette d'entraînement.

À la fin de chaque phase (ou plus tôt si les contraintes changent durablement), Raymond effectue un bilan approfondi : il retrouve les objectifs validés et leurs critères, compare prévu/réalisé, les intensités, la tolérance et les indicateurs comparables sur plusieurs observations. Il distingue progrès plausible, stabilité et manque de données. Il explique si la méthode reste pertinente. Selon le résultat, il propose de poursuivre la phase, la prolonger, modifier le stimulus, alléger ou passer à la suivante. Il explique les raisons et les conséquences sur l'objectif final. Les décisions et le nouveau plan sont validés puis enregistrés à l'extérieur du chat. Voir [le prompt de bilan de phase](../prompts/09-bilan-phase.md).

## 6. Exemple pour un débutant

Un cycliste souhaite préparer sa première randonnée vallonnée. Il dispose d'un home-trainer et d'un compteur. Raymond lui demande son objectif, son temps disponible et ses données déjà enregistrées. Il constate une référence de puissance incertaine ; il discute d'un test adapté ou d'une calibration provisoire. Il propose une phase de base, explique les séances faciles et les critères retenus, puis prépare une semaine compatible avec les créneaux. Au bilan hebdomadaire, une séance reportée pour fatigue n'est pas rattrapée mécaniquement. À la fin de la phase, la tolérance et la régularité observées guident la décision de passer au développement ou de prolonger la base. Il s'agit d'un exemple fictif, non d'une prescription universelle.

[Exemple synthétique de dialogue et reprise](../examples/parcours-manuel.md) : une semaine perturbée, une décision expliquée, validée et sauvegardée.

## 7. Points à vérifier pendant le bêta-test

- Le coach explique les choix et n'impose ni marque, ni méthode, ni test maximal.
- Il distingue données réelles, estimations, inconnues et résultats vérifiés.
- Il propose un plan lisible, une routine configurable et un bilan de fin de phase.
- Il demande l'accord avant écriture ou activation d'une automatisation.
- Il relit les référentiels externes plutôt que de dépendre de souvenirs de conversation.
- Il signale les capacités absentes et propose une solution manuelle.
