# Contribuer à CoachRaymond

Avant toute contribution, lire les [règles de confidentialité](docs/confidentialite.md). Le dépôt est public et ne doit recevoir aucune donnée d'athlète ou d'accès privé, même anonymisée. Toute demande de support ou exemple de comportement doit rester synthétique. Les contributions originales au kit sont proposées sous [CC BY-NC 4.0](LICENSE) ; ne soumettre que des contenus dont vous détenez les droits nécessaires.

## Organisation du dépôt

| Emplacement | Contenu |
|---|---|
| [`prompts/`](prompts/) | Prompts d'amorçage, maintenance et coaching ; les fichiers numérotés 00–09 suivent le cycle opérationnel. |
| [`docs/`](docs/) | Guides, architecture, méthodologie, intégrations, confidentialité et validation. |
| [`templates/`](templates/) | Modèles de continuité, profil et registre, à compléter hors du dépôt. |
| [`examples/`](examples/) | Architectures et exemples de configuration sans données d'athlète. |
| [`tests/`](tests/) | Scénarios de validation synthétiques. |
| [`assets/`](assets/) | Schémas et sources des illustrations. |
| [`CHANGELOG.md`](CHANGELOG.md) | Historique des versions documentaires et conséquences pour le coach. |

Les fichiers BOOTSTRAP.md et UPDATE.md à la racine sont uniquement des liens de compatibilité pour les anciens prompts ; le contenu canonique se trouve dans `prompts/`. Ne dupliquez pas les instructions dans ces fichiers. Aucun moteur ni skill exécutable n'est fourni à ce stade ; ne créez pas de dossier vide pour une extension hypothétique.

## Modifier le référentiel

- Garder le README comme page d'accueil ; développer chaque sujet à son emplacement dédié.
- Maintenir une seule version complète de chaque prompt ; référencer les règles méthodologiques plutôt que les recopier intégralement.
- Mettre à jour le [changelog](CHANGELOG.md) dans la même révision que les modifications, préciser les impacts et les actions nécessaires.
- Contrôler les liens, contradictions, données personnelles et métadonnées ; compléter les [scénarios de test](tests/scenarios.md) pour tout nouveau comportement.
- Distinguer une validation documentaire d'un essai réel ou d'une efficacité physiologique prouvée.
