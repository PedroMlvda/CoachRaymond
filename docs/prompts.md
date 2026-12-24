# Documentation des prompts

## Configuration

Le fichier 00 est l'instruction permanente. Les fichiers 01 à 08 sont des demandes à adresser à **votre propre agent** selon le besoin. N'installez pas tous les prompts comme instructions permanentes : ils ont des déclencheurs différents. Le coach doit disposer des documents méthodologiques et consulter le profil et la dernière décision validée dans les référentiels externes désignés. Il ne conserve pas de copie durable de ces données dans sa mémoire propre. Si les documents ne sont pas accessibles, fournissez-les explicitement. Les liens ne donnent pas accès à vos comptes. Choisissez une source de vérité externe principale et un référentiel externe complémentaire uniquement pour les catégories qu'elle ne couvre pas ; voir [architecture](architecture.md).

| Prompt | Quand l'utiliser | Résultat |
|---|---|---|
| [00 — Instructions permanentes](../prompts/00-instructions-agent.md) | Création de l'agent | Rôle, règles, workflow et garde-fous |
| [01 — Initialisation](../prompts/01-initialisation.md) | Première configuration | Profil, inventaire et accès |
| [02 — Audit initial](../prompts/02-audit-initial.md) | Début de saison ou changement de coach | Historique, qualité et références |
| [03 — Planification saison](../prompts/03-planification-saison.md) | Objectif ou saison | Phases, critères de transition et première semaine |
| [04 — Bilan hebdomadaire / replanification](../prompts/04-bilan-replanification.md) | Chaque semaine et imprévu | Bilan et nouvelle proposition |
| [05 — GO / séance du jour](../prompts/05-seance-du-jour.md) | Juste avant de rouler | Séance contextualisée ou repos |
| [06 — Analyse de séance](../prompts/06-analyse-seance.md) | Après une activité | Exécution, ressenti et prochaine décision |
| [07 — Références physiologiques](../prompts/07-references-physiologiques.md) | Incohérences, séances faciles, changement de matériel | Registre, hypothèses et options à valider |
| [08 — Challenge et validation](../prompts/08-challenge-validation.md) | Audit des recommandations ou des intégrations | Écarts, tests et décision de mise en service |

## Exemple d'utilisation

1. Après l'initialisation, lancer 02 puis 03. Valider le plan avant de le considérer actif.
2. Effectuer une revue chaque semaine (04), lancer 05 à la demande et 06 après une séance importante.
3. Lancer 07 lorsque le ressenti et les puissances prescrites divergent de façon répétée. Lancer 08 avant une nouvelle capacité.
4. Mettre à jour le profil et le registre dans leurs référentiels externes, avec les seules valeurs confirmées et après validation. Ne pas recopier une ancienne FTP dans toutes les plateformes ni transformer une estimation en mesure.

Le résultat normal est une **proposition**, pas une écriture. Si l'agent ne peut pas accéder à une source ou créer un entraînement exportable, il doit le dire et produire un format textuel exploitable. Un rappel ou une synchronisation nécessite une capacité effectivement disponible et configurée.

Voir aussi [méthodologie](methodologie.md), [architecture](architecture.md), [profil](../templates/profil-athlete.md), [registre](../templates/registre-references.md) et [scénarios de test](../tests/scenarios.md).
