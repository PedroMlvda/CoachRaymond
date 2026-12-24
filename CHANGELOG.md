# Journal des modifications — CoachRaymond

Ce document permet à l'utilisateur et à son agent IA de comprendre ce qui évolue dans le kit. Les versions documentaires ne garantissent pas la disponibilité de connecteurs ou d'automatismes, ni l'efficacité physiologique individuelle. Les modifications portent sur les prompts et la documentation.

Pour configurer : [BOOTSTRAP](prompts/BOOTSTRAP.md). Pour maintenir le coach : [HEALTHCHECK](prompts/HEALTHCHECK.md), [UPDATE](prompts/UPDATE.md) et [REALIGN](prompts/REALIGN.md).

## 0.1.0-beta.3 — 24 décembre 2026

- **Continuité** : deux rôles de source de vérité, dossier privé minimal et journal de décisions approuvées, sauvegarde manuelle en Chat ou écriture vérifiée en Agent. Reprise sans entretien complet si les données nécessaires sont disponibles.
- **Amorçage** : noyau court, chargement progressif, paquet manuel documenté et reçu d'adoption explicite, y compris si partielle.
- **Qualité** : qualification séparée du coaching manuel, de la lecture, de l'écriture/rappels et de la prédiction ; verdict de séance à quatre états, qualité de mesure distincte de la source canonique, durabilité descriptive distincte des prédictions.
- **Bêta-test** : exemple synthétique de dialogue/reprise, cinq parcours à exécuter, fiche de résultat et défaillances d'intégration. Aucune compatibilité ni efficacité sportive nouvellement démontrée.
- **Licence** : CC BY-NC 4.0 pour les contenus originaux, droits tiers exclus, usage commercial soumis à autorisation séparée.

**Impact utilisateur :** lancer [UPDATE](prompts/UPDATE.md), choisir ou compléter le [dossier de continuité](docs/continuite.md) à partir des informations déjà validées, puis tester une reprise en conversation neuve. Ne pas réinitialiser ni modifier le plan ou les permissions sans accord. Les accords tactiques automatiques ne sont pas introduits.

## 0.1.0-beta.2 — 24 décembre 2026

- **Health Check** : diagnostic récurrent en lecture seule, comparaison de versions et contrôle de fidélité aux règles sur les décisions observables ; les écarts sont priorisés et séparés des doutes et points non vérifiables.
- **Réalignement** : prompt ciblé pour corriger les dérives confirmées sans réinitialiser ni modifier le plan, les références ou les accès sans accord. UPDATE reste la procédure de mise à jour documentaire.
- **Documentation** : README recentré sur le démarrage et les liens ; détails transférés vers l'architecture, le guide de démarrage, la confidentialité et les contributions. Schémas et contenu méthodologique conservés ; la règle détaillée de source de vérité n'est plus dupliquée dans la méthodologie, qui renvoie à l'architecture.
- **Organisation** : tous les prompts canoniques dans `prompts/` ; les anciens fichiers racine BOOTSTRAP.md et UPDATE.md restent de courts liens de compatibilité pour les agents déjà configurés. Les références internes pointent vers le nouvel emplacement.
- **Validation** : scénarios synthétiques supplémentaires pour le Health Check et le réalignement, à exécuter sur les environnements cibles.

**Impact utilisateur :** utiliser [UPDATE](prompts/UPDATE.md) pour adopter les nouvelles instructions, puis lancer [HEALTHCHECK](prompts/HEALTHCHECK.md) régulièrement. Pas de changement automatique du plan ou de la configuration ; aucune migration de données nécessaire.

## 0.1.0-beta.1 — 24 décembre 2026

**Première version documentaire suivie dans ce changelog.** Il s'agit d'une version de travail bêta, pas d'une publication d'un logiciel ni d'un tag Git.

### Nouveautés

- Prompt de mise à jour dédié : lecture de la dernière révision, comparaison, restitution des changements, adoption des clarifications et validation préalable des changements importants.
- Changelog lisible par l'utilisateur et son agent, accessible depuis le démarrage.
- Exemples d'environnements IA : simple chat ChatGPT, projet ChatGPT, Dot, OpenClaw et Hermes Agent.
- Guide de démarrage destiné aux novices : assessment initial, critères de choix de méthodologie, test FTP conditionnel, phases d'entraînement et bilans de fin de phase.
- Proposition de bilan le dimanche, rappels le matin des séances validées et pesée hebdomadaire facultative avec paramètres personnalisables.
- Schémas d'architecture enrichis, produits et marques mieux identifiés ; configuration de référence de l'auteur corrigée (TrainerRoad n'en fait pas partie).

### À retenir pour une mise à jour

| Type de changement | Impact | Action pour l'agent |
|---|---|---|
| Documentation, environnement IA, illustrations | Explications plus claires | Relire et adopter les clarifications |
| Évaluation initiale et test FTP | Nouvelle option conditionnelle | Ne pas relancer l'évaluation ou le test sans motif et accord |
| Phases et bilans | Critères de réévaluation plus explicites | Expliquer et soumettre les changements du plan actif |
| Routine et rappels | Options supplémentaires | Proposer si pertinent ; ne pas créer d'automatisation sans accord et capacité vérifiée |
| Mise à jour | Procédure dédiée | Suivre UPDATE.md, préserver la configuration |

Fichiers clés : [README.md](README.md), [BOOTSTRAP.md](prompts/BOOTSTRAP.md), [UPDATE.md](prompts/UPDATE.md), [guide de démarrage](docs/guide-demarrage.md), [documentation des prompts](docs/prompts.md), [bilan de phase](prompts/09-bilan-phase.md), [configuration de référence](examples/configuration-auteur.md).

### Limites connues

- Si le dépôt est privé, l'accès doit être accordé ou les fichiers fournis manuellement.
- ChatGPT gratuit peut servir en mode manuel ; la connexion automatisée nécessite un outil compatible. La nouvelle [documentation des intégrations](docs/integrations.md) distingue l'API personnelle Garmin, l'API Intervals.icu et les capacités de l'environnement IA.
- Les intégrations, rappels et capacités d'écriture dépendent de l'environnement IA et des droits disponibles.
- Les scénarios de validation sont documentés et restent à exécuter sur les environnements cibles.

## Antérieur à la première version suivie

Le socle existant comportait déjà une architecture générique, une source de vérité externe, la règle de mémoire minimale, une méthodologie fondée sur des références scientifiques, les prompts de coaching et le démarrage unique. L'historique précis antérieur reste consultable dans les commits Git ; aucune version ni date de publication rétroactive n'est attribuée.

## Convention pour les prochaines modifications

Ajouter les nouvelles entrées en haut, avec numéro de version documentaire, date, nouveautés, changements, corrections, impacts sur l'utilisateur et actions éventuelles de migration. Signaler les changements incompatibles, les limites et les fichiers concernés. Distinguer une modification documentaire d'une fonctionnalité réellement testée. Les changements doivent être inscrits dans ce journal dans la même révision que les documents concernés. Le SHA Git exact identifie une révision ; le changelog décrit son contenu fonctionnel. Ne jamais y inclure de données personnelles, comptes ou secrets.
