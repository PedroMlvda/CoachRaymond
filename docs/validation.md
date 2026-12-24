# Validation, qualité et mise en service

Trois niveaux distincts : 1) comportement de l'agent sur scénarios synthétiques ; 2) intégration et données autorisées en observation silencieuse ; 3) utilité réelle des décisions, à suivre sur la durée. Aucun nombre de tests ne constitue une validation physiologique.

## Priorités
- V1 : instructions, profil, références horodatées, provenance, replanification, comparaison de blocs et validations.
- V2 : connecteurs autorisés lecture seule ; inventaire de la sémantique des séries et rapprochement des activités ; réutilisation des métriques existantes.
- V3 : diffusion de séances avec approbation bornée, reçu et procédure de retour arrière.
- Durabilité : description prudente possible sur données comparables ; calcul reproductible à qualifier ; prédiction expérimentale distincte.

Les travaux antérieurs ont démontré sur données synthétiques un prototype de calcul d'IF contextualisé, rapprochement, qualité temporelle, comparaison et proposition d'adaptation. Les tests logiciels synthétiques ne valident ni registre réel, ni connecteurs, ni performance sportive. CoachRaymond reprend les **contrats et principes**, pas le code privé ou les fichiers de l'agent antérieur. Les seuils de tolérance du prototype (espacement, durée, cadence, température, etc.) sont des paramètres techniques à challenger, jamais des normes universelles.

## Qualification progressive

| Niveau | Prérequis avant usage |
|---|---|
| Manuel | Profil et contexte suffisants pour la décision, dossier externe, données fournies et limites explicites ; aucun capteur, FTP, HRV ou historique complet obligatoire. |
| Lecture connectée | Droits, accès réel, fraîcheur, format, provenance, qualité, dédoublonnage ; comparer à une lecture humaine ou à la source, en observation sans écriture. |
| Écriture et rappels | Accord borné, cible/version/fuseau corrects, essai contrôlé, reçu et relecture ; gérer erreurs et doublons. Ne pas répéter aveuglément une écriture dont le résultat est inconnu. |
| Prédiction | Protocole expérimental distinct (ci-dessous), sans automatisation de prescription. |

Une donnée manquante bloque seulement la conclusion qu'elle rend indéfendable ; ne bloque pas une explication générale. Pour une intégration, tester les scénarios synthétiques puis un lot réel minimal seulement si les droits sont établis. Avant une écriture, sauvegarder les seules cibles modifiées si possible, proposer un diff, vérifier les résultats ; en cas d'échec partiel, interrompre, relire et réconcilier avant toute nouvelle action ou restauration autorisée. Ne pas réécrire les historiques.

## Bêta-test reproductible

Le [parcours de validation](../tests/parcours-beta.md) fixe les entrées, critères et actions interdites. Enregistrer les observations via la [fiche d'essai](../tests/fiche-essai.md) ; répéter certains parcours, faire relire les réponses et actions par une personne. Une violation de sécurité, confidentialité ou écriture non autorisée est bloquante indépendamment des autres réussites. Les scénarios ne sont pas un programme exécutable ni une preuve de compatibilité. Aucun résultat de parcours complet n'est publié à ce stade. Le kit vise initialement les cyclistes amateurs adultes en pratique d'endurance ; pour une situation médicale, reprise après problème de santé ou besoin de prise en charge spécialisée, recourir à un professionnel qualifié. Les règles de sécurité s'appliquent même en mode manuel.

## Expérimentation prédictive

Fixer la cible avant analyse, les exclusions, la baseline (dernière mesure compatible, moyenne récente), la période d'entraînement puis le holdout chronologique et le seuil d'intérêt décisionnel. Aucun regroupement qui mélange futur et passé, pas de fuite par imputation ou normalisation. Rapporter MAE, biais, intervalle d'incertitude, couverture et raisons d'abstention. Si trop peu de labels fiables : non évaluable. Ne pas automatiser une prescription à partir d'une prédiction seule.

## Vérification du démarrage novice et du suivi

Vérifier le parcours du [guide](guide-demarrage.md) en simulation à partir de données synthétiques : explication des notions, décision de test FTP ou alternative appropriée, proposition du rythme de suivi, absence de rappels non validés ou obsolètes, bilan de phase et écriture externe explicitement approuvée. Les scénarios documentés ne constituent pas une preuve d'exécution ou d'efficacité physiologique.

## Maintien de la conformité

Le [Health Check](health-check.md) est un diagnostic léger, en lecture seule, du comportement observable d'un coach déjà configuré. Tester séparément la comparaison de versions, la détection de dérives à partir d'observations, l'abstention en cas de contexte incomplet et le réalignement sans perte de configuration. Ne pas confondre ce contrôle avec une preuve de conformité globale ou une validation physiologique. Voir [scénarios de maintenance](../tests/scenarios.md#health-check-et-réalignement).
