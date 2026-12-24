# Documentation des prompts

## Démarrage automatique — recommandé

Copiez le [prompt de démarrage unique](../prompts/BOOTSTRAP.md) dans votre environnement IA : simple chat ChatGPT, projet ChatGPT, agent Dot d'OpenAI / ChatGPT, OpenClaw, Hermes Agent ou autre assistant compatible. Voir les [options de démarrage](guide-demarrage.md#1-créer-le-coach-et-choisir-ses-outils). L'agent lit le dépôt et récupère les instructions permanentes, les documents de référence et le prompt d'initialisation. Ensuite, il mobilise les prompts opérationnels à la demande, sans vous obliger à connaître leurs numéros. Le dépôt privé nécessite un accès GitHub autorisé ; un dépôt public n'en exige pas si l'agent sait le consulter. En cas d'impossibilité, fournissez manuellement les documents. L'amorçage ne crée pas de connecteurs ni d'accès aux données sportives.

## Maintenance d'un coach existant

| Prompt de maintenance | Usage |
|---|---|
| [HEALTHCHECK](../prompts/HEALTHCHECK.md) | Contrôle de dérive périodique du comportement ; recommandation UPDATE et réalignement, sans modification automatique |
| [UPDATE](../prompts/UPDATE.md) | Actualiser le référentiel à partir du [changelog](../CHANGELOG.md), sans réinitialiser |
| [REALIGN](../prompts/REALIGN.md) | Corriger les écarts confirmés par rapport à la version applicable, sans modifier le plan sans accord |

Voir le [guide de maintenance et Health Check](health-check.md).

## Configuration manuelle (solution de repli)

Le fichier 00 est l'instruction permanente. Les fichiers 01 à 09 sont des demandes à adresser à **votre propre agent** selon le besoin. N'installez pas tous les prompts comme instructions permanentes : ils ont des déclencheurs différents. Le coach doit consulter le dossier de continuité et les référentiels externes. Le paquet manuel minimal, à télécharger depuis une seule révision (ou un ZIP GitHub daté), contient README, CHANGELOG, `prompts/BOOTSTRAP.md`, 00 et 01, `docs/architecture.md`, `docs/continuite.md`, `docs/confidentialite.md` et `templates/dossier-continuite.md`. Fournir ensuite `docs/methodologie.md` avant une décision d'entraînement, `docs/approches-entrainement.md` avant le choix de stratégie, les prompts opérationnels pertinents et les autres documents selon le besoin. Ne pas annoncer une adoption complète de fichiers non lus. Il ne conserve pas de copie durable de ces données dans sa mémoire propre. Si les documents ne sont pas accessibles, fournissez-les explicitement. Les liens ne donnent pas accès à vos comptes. Choisissez une source de vérité externe principale et une source de vérité du coaching, dans le même service ou un document complémentaire privé ; voir [architecture](architecture.md).

| Prompt | Quand l'utiliser | Résultat |
|---|---|---|
| [00 — Instructions permanentes](../prompts/00-instructions-agent.md) | Création de l'agent | Rôle, règles, workflow et garde-fous |
| [01 — Initialisation](../prompts/01-initialisation.md) | Première configuration | Profil, inventaire et accès |
| [02 — Audit initial](../prompts/02-audit-initial.md) | Début de saison ou changement de coach | Historique, qualité, références et choix argumenté d'approche |
| [03 — Planification saison](../prompts/03-planification-saison.md) | Objectif ou saison | Phases, répartition des intensités, critères de transition et première semaine |
| [04 — Bilan hebdomadaire / replanification](../prompts/04-bilan-replanification.md) | Chaque semaine et imprévu | Bilan et nouvelle proposition |
| [05 — GO / séance du jour](../prompts/05-seance-du-jour.md) | Juste avant de rouler | Séance contextualisée ou repos |
| [06 — Analyse de séance](../prompts/06-analyse-seance.md) | Après une activité | Exécution, ressenti et prochaine décision |
| [07 — Références physiologiques](../prompts/07-references-physiologiques.md) | Incohérences, séances faciles, changement de matériel | Registre, hypothèses et options à valider |
| [08 — Challenge et validation](../prompts/08-challenge-validation.md) | Audit des recommandations ou des intégrations | Écarts, tests et décision de mise en service |
| [09 — Bilan de phase](../prompts/09-bilan-phase.md) | Fin de phase ou changement durable | Critères de sortie, décision argumentée et proposition de phase suivante |

## Exemple d'utilisation

1. Après l'initialisation, demander un audit puis un programme de préparation (02 et 03). Valider le plan avant de le considérer actif.
2. Demander son bilan chaque semaine (04), dire « GO » pour la séance du jour (05) ou demander une analyse après une séance (06).
3. Signaler une difficulté ou une séance trop facile pour réévaluer les références (07) ; demander un audit avant une nouvelle capacité (08). L'agent sélectionne et lit lui-même le prompt correspondant si GitHub est accessible.
4. À la fin de chaque phase, effectuer un bilan approfondi (09) et valider la suite. La routine proposée est un bilan le dimanche, un rappel le matin des séances approuvées et, si souhaité, une pesée hebdomadaire au jour et à l'heure choisis.
5. Contrôler périodiquement la fidélité du coach avec HEALTHCHECK ; utiliser UPDATE ou REALIGN uniquement selon son diagnostic et votre accord.
6. Mettre à jour le [dossier de continuité](continuite.md), le profil et le registre dans leurs référentiels externes, avec les seules valeurs confirmées et après validation. Ne pas recopier une ancienne FTP dans toutes les plateformes ni transformer une estimation en mesure.

Le résultat normal est une **proposition**, pas une écriture. Si l'agent ne peut pas accéder à une source ou créer un entraînement exportable, il doit le dire et produire un format textuel exploitable. Un rappel ou une synchronisation nécessite une capacité effectivement disponible et configurée.

Voir aussi [guide de démarrage](guide-demarrage.md), [approches d'entraînement](approches-entrainement.md), [méthodologie](methodologie.md), [architecture](architecture.md), [profil](../templates/profil-athlete.md), [registre](../templates/registre-references.md) et [scénarios de test](../tests/scenarios.md).
