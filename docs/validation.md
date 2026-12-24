# Validation, qualité et mise en service

Trois niveaux distincts : 1) comportement de l'agent sur scénarios synthétiques ; 2) intégration et données autorisées en observation silencieuse ; 3) utilité réelle des décisions, à suivre sur la durée. Aucun nombre de tests ne constitue une validation physiologique.

## Priorités
- V1 : instructions, profil, références horodatées, provenance, replanification, comparaison de blocs et validations.
- V2 : connecteurs autorisés lecture seule ; inventaire de la sémantique des séries et rapprochement des activités ; réutilisation des métriques existantes.
- V3 : diffusion de séances avec approbation bornée, reçu et procédure de retour arrière.
- Expérimental : durabilité descriptive puis prédiction de cible proche uniquement après contrôle de la qualité, droits et bénéfice.

Les travaux antérieurs ont démontré sur données synthétiques un prototype de calcul d'IF contextualisé, rapprochement, qualité temporelle, comparaison et proposition d'adaptation. Les tests logiciels synthétiques ne valident ni registre réel, ni connecteurs, ni performance sportive. CoachRaymond reprend les **contrats et principes**, pas le code privé ou les fichiers de l'agent antérieur. Les seuils de tolérance du prototype (espacement, durée, cadence, température, etc.) sont des paramètres techniques à challenger, jamais des normes universelles.

## Avant toute activation

Valider le référentiel maître externe, les appuis externes complémentaires, le profil, la référence applicable, les permissions et la complétude, le format, la méthode de calcul et les paramètres. Vérifier qu'une nouvelle session reconstitue son contexte depuis les référentiels externes et que les données durables ne dépendent pas de la mémoire de l'agent. Tester les [cas synthétiques](../tests/scenarios.md), puis un lot réel minimal seulement si les droits sont établis. Comparer à une lecture humaine/des métriques de référence, inspecter les abstentions. Faire une observation silencieuse sans écriture ; décider avant activation à partir d'une grille d'acceptation. Versionner code/règles et proposer un diff ciblé ; sauvegarder uniquement les cibles modifiées et vérifier les empreintes. Arrêter et restaurer le lot en cas d'échec. Ne pas réécrire les historiques.

## Expérimentation prédictive

Fixer la cible avant analyse, les exclusions, la baseline (dernière mesure compatible, moyenne récente), la période d'entraînement puis le holdout chronologique et le seuil d'intérêt décisionnel. Aucun regroupement qui mélange futur et passé, pas de fuite par imputation ou normalisation. Rapporter MAE, biais, intervalle d'incertitude, couverture et raisons d'abstention. Si trop peu de labels fiables : non évaluable. Ne pas automatiser une prescription à partir d'une prédiction seule.

## Vérification du démarrage novice et du suivi

Vérifier le parcours du [guide](guide-demarrage.md) en simulation à partir de données synthétiques : explication des notions, décision de test FTP ou alternative appropriée, proposition du rythme de suivi, absence de rappels non validés ou obsolètes, bilan de phase et écriture externe explicitement approuvée. Les scénarios documentés ne constituent pas une preuve d'exécution ou d'efficacité physiologique.

## Maintien de la conformité

Le [Health Check](health-check.md) est un diagnostic léger, en lecture seule, du comportement observable d'un coach déjà configuré. Tester séparément la comparaison de versions, la détection de dérives à partir d'observations, l'abstention en cas de contexte incomplet et le réalignement sans perte de configuration. Ne pas confondre ce contrôle avec une preuve de conformité globale ou une validation physiologique. Voir [scénarios de maintenance](../tests/scenarios.md#health-check-et-réalignement).
