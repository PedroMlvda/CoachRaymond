# CoachRaymond

**Créez votre coach cycliste IA, adaptatif et fondé sur les sciences de l'entraînement.**

Raymond vous accompagne de l'évaluation initiale à la préparation d'un objectif : choix de la stratégie, planification indoor/outdoor, analyse des séances et adaptations validées ensemble. Il utilise vos référentiels sportifs externes (Garmin Connect, Intervals.icu, etc.), sans imposer de fournisseur ni maintenir un historique athlète dans sa mémoire.

## Démarrage — un seul prompt

Dans une conversation ChatGPT, un projet ChatGPT, un agent Dot, OpenClaw, Hermes ou un autre environnement IA compatible, copiez :

```text
Configure-toi comme mon coach cycliste CoachRaymond.
Consulte https://github.com/PedroMlvda/CoachRaymond,
lis prompts/BOOTSTRAP.md et applique-le.
Si tu ne peux pas accéder au dépôt, demande-moi les fichiers
nécessaires plutôt que d'inventer leur contenu.
```

- **Chat sans connecteur :** exports sportifs et [dossier de continuité privé](docs/continuite.md) conservé par vous (fichier local, Drive, OneDrive, Notion, etc.).
- **Agent connecté :** intégrations et rappels possibles uniquement si les capacités, les droits et les accès sont vérifiés.

[Guide de démarrage pas à pas](docs/guide-demarrage.md) · [Intégrations et prérequis](docs/integrations.md)

## Suivre et maintenir votre coach

| Besoin | Prompt à utiliser |
|---|---|
| Première configuration | [BOOTSTRAP](prompts/BOOTSTRAP.md) |
| Vérifier que le coach reste fidèle à la méthode | [HEALTHCHECK](prompts/HEALTHCHECK.md) |
| Adopter les nouveautés du dépôt | [UPDATE](prompts/UPDATE.md) |
| Corriger les dérives constatées, sans repartir de zéro | [REALIGN](prompts/REALIGN.md) |

Exécutez le [Health Check](docs/health-check.md) régulièrement, par exemple une fois par mois ou si le comportement du coach devient incohérent. Le contrôle recommande une mise à jour ou fournit un prompt de réalignement si nécessaire. Il ne modifie rien automatiquement.

## Documentation

| Sujet | Consulter |
|---|---|
| Philosophie, données et échanges entre outils | [Architecture](docs/architecture.md) · [Continuité et traçabilité](docs/continuite.md) |
| Approches, phases et choix de stratégie | [Méthodologie](docs/methodologie.md) · [Approches d'entraînement](docs/approches-entrainement.md) |
| Déroulement du coaching et exemples | [Guide de démarrage](docs/guide-demarrage.md) · [Catalogue des prompts](docs/prompts.md) |
| Exemple réel de configuration technique, sans données personnelles | [Configuration de référence de l'auteur](examples/configuration-auteur.md) |
| Qualité, scénarios de test et limites | [Validation](docs/validation.md) |
| Protection des données et contributions | [Confidentialité](docs/confidentialite.md) · [Contribuer](CONTRIBUTING.md) |

## État du projet

Le projet est en phase bêta : un kit de prompts et de documentation, pas un service hébergé, un connecteur opérationnel ou un logiciel médical. Lisez le [journal des modifications](CHANGELOG.md). Les instructions décrivent le comportement attendu ; leur respect dépend du modèle et des outils disponibles. Les intégrations et automatismes doivent être qualifiés séparément.

**Confidentialité :** ne publiez aucune donnée personnelle, activité réelle, donnée de santé, clé API ou configuration privée, y compris dans les issues et pull requests. Consultez les [règles complètes](docs/confidentialite.md).

**Licence :** [CC BY-NC 4.0](LICENSE) pour les contenus originaux du kit ; partage et adaptation non commerciaux avec attribution à CoachRaymond, lien vers la licence et indication des changements. Aucun usage commercial sans autorisation séparée. Les éléments tiers conservent leurs droits propres ([portée](docs/confidentialite.md#licence)).
