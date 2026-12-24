# CoachRaymond

Documentation et méthodes réutilisables pour configurer un agent IA de coaching cycliste amateur, quel que soit son modèle de langage ou son environnement. Le projet est privé pendant sa conception.

## Objectifs

- Planification adaptative selon les disponibilités réelles et les séances effectuées.
- Analyse reproductible de la performance, de la récupération et de la durabilité.
- Références physiologiques datées, sourcées et réévaluables.
- Recommandations expliquées, incertitude explicite et validation humaine des changements.
- Réutilisation des outils existants avant tout développement redondant.

## Règles impératives de confidentialité

Ce dépôt contient exclusivement des instructions génériques, des références publiques dont l'utilisation est autorisée, du code réutilisable et des exemples entièrement synthétiques.

Ne jamais intégrer de données personnelles d'athlètes ou de tiers, même anonymisées : aucune activité réelle, donnée de santé, FTP individuelle, localisation, historique sportif, compte rendu médical, fichier FIT/GPX réel, mémoire privée d'agent, journal de conversation, identifiant, clé API, jeton ou configuration privée. Les profils utilisateurs restent dans leurs environnements privés respectifs.

Avant chaque commit, contrôler le contenu, les exemples, les noms de fichiers et les métadonnées. En cas de doute, exclure le fichier. Ne jamais supposer que le caractère privé du dépôt autorise la publication de données personnelles. Cette règle s'applique également aux issues, pull requests et pièces jointes.

## Organisation prévue

- docs/ : méthodologie de coaching, physiologie, architecture et validation.
- prompts/ : instructions génériques transférables à un agent.
- skills/ : adaptations facultatives pour les environnements d'agents, dont OpenClaw.
- examples/ : scénarios fictifs et jeux de données synthétiques.
- engine/ et tests/ : outils éventuels, uniquement si leur utilité est démontrée.

## Principes de développement

Privilégier la simplicité, la traçabilité, les tests et la sécurité. Ne pas présenter une estimation comme une mesure, un indice de charge comme un diagnostic, ni une prédiction comme une certitude. Ne pas modifier automatiquement les plans ni les seuils médicaux. Les adaptations de charge et les écritures vers les plateformes doivent respecter les autorisations de l'utilisateur.

Les données et les licences des services tiers doivent être vérifiées avant toute intégration. La mise en public du dépôt et le choix d'une licence de redistribution feront l'objet d'une décision distincte.
