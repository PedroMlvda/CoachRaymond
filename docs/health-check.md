# Health Check — contrôler la fidélité de Raymond au référentiel

Le Health Check est un contrôle périodique du **fonctionnement du coach** (ce n'est ni un bilan de santé ni un test physiologique). Une longue conversation, des reprises de contexte ou une mise à jour peuvent entraîner une dérive progressive : Raymond n'applique plus systématiquement une règle, oublie une validation ou se fie à un vieux souvenir.

Le [prompt HEALTHCHECK](../prompts/HEALTHCHECK.md) compare les comportements observables avec les règles documentaires et distingue une version ancienne, un comportement non conforme et un manque de preuves. Il ne faut pas relancer un assessment sportif simplement pour vérifier le coach.

## Quand le lancer

Une fois par mois est un point de départ conseillé, adaptable à votre utilisation. Lancez-le aussi après un changement de conversation ou d'agent, une mise à jour, ou dès qu'une recommandation vous semble incohérente. La commande fonctionne manuellement dans un chat ou un agent. Un rappel récurrent n'est possible que si votre environnement le permet, et uniquement après accord ; aucun planning n'est créé par ce prompt.

Copiez [HEALTHCHECK.md](../prompts/HEALTHCHECK.md) dans votre conversation existante, ou demandez simplement :

```text
Raymond, lance un Health Check en lisant prompts/HEALTHCHECK.md
dans le dépôt https://github.com/PedroMlvda/CoachRaymond.
Liste les dérives constatées, recommande ou non UPDATE
et propose un prompt de réalignement si nécessaire.
Ne modifie rien automatiquement.
```

Si le dépôt n'est pas accessible, fournissez les documents de référence ; un contrôle sans historique ou sans version identifiable reste partiel.

## Ce qui est vérifié

- La source de vérité externe, la fraîcheur des données, la provenance et la mémoire minimale.
- La stratégie, les phases, les séances et la replanification par rapport aux objectifs et aux contraintes.
- Les références de puissance et d'intensité, les estimations, les comparaisons et les limites.
- La validation humaine et l'exécution vérifiée des intégrations ou rappels.
- Le respect des garde-fous et la qualité du dialogue.

Le coach examine ce qu'il peut réellement relire et indique la période couverte. Il cite les règles, les décisions observables et les limites de son contrôle. Une auto-évaluation n'est pas un audit indépendant des systèmes ni une garantie de conformité ; une action non visible reste non vérifiable, pas conforme par défaut.

## Comprendre le rapport et choisir l'action

| Situation | UPDATE | Réalignement |
|---|---|---|
| Référentiel à jour, comportement conforme dans le périmètre | Non | Non |
| Référentiel plus récent avec changements pertinents, pas de dérive confirmée | Oui : comparer/adopter les changements | Non à ce stade |
| Référentiel à jour, comportement contraire à une règle applicable | Non | Oui |
| Nouvelle version pertinente et dérives confirmées | Oui, puis recontrôler | Corriger les écarts restants ; suspendre sans délai toute action risquée |
| Historique ou version indisponible | Indéterminé si la version ne peut être comparée | À confirmer selon les preuves |

Le [prompt UPDATE](../prompts/UPDATE.md) met à jour les documents et règles selon votre accord. Le [prompt REALIGN](../prompts/REALIGN.md) corrige les écarts de comportement ciblés sans réinitialiser l'agent. Le Health Check vous donne un texte adapté à copier si des dérives sont confirmées : il n'exécute aucune correction automatiquement.

## Exemple de rapport (fictif)

**Statut :** dérives détectées ; contrôle partiel (historique récent visible uniquement).

| Priorité | Écart confirmé | Référence | Correction |
|---|---|---|---|
| Importante | Une séance manquée a été ajoutée au programme suivant sans réévaluation. | Instructions permanentes : pas de rattrapage mécanique. | Réexaminer créneaux, stimulus et récupération ; proposer les adaptations avant validation. |
| Mineure | Un choix de séance n'était pas expliqué. | Méthodologie : justification du stimulus et de la place dans le plan. | Expliquer brièvement le but de chaque séance. |

**UPDATE :** non, version de référence identique dans cet exemple.  
**Réalignement :** oui, corriger les deux comportements dans les prochaines décisions.

Prompt proposé :

> Raymond, applique la procédure du fichier prompts/REALIGN.md. Corrige les deux écarts constatés : ne prévois plus de rattrapage mécanique d'une séance manquée ; justifie le but de chaque séance. Relis les règles concernées de la version déjà adoptée et vérifie ces comportements avec un exemple synthétique. Ne modifie pas mon plan validé sans mon accord et ne relance pas mon initialisation.

Ces exemples ne sont pas un résultat de test réellement exécuté. Si une dérive est critique (confidentialité, sécurité, écriture non autorisée), le coach signale le risque et suspend l'action concernée, même si la mise à jour est encore en attente. Votre rapport privé ne doit pas être publié dans GitHub.

## Différence avec les autres contrôles

- [Bilan hebdomadaire](../prompts/04-bilan-replanification.md) et [bilan de phase](../prompts/09-bilan-phase.md) : examinent l'entraînement.
- [Challenge et validation](../prompts/08-challenge-validation.md) : audit approfondi des capacités, intégrations, méthodes ou propositions avant mise en service.
- Health Check : contrôle léger et récurrent de la fidélité du comportement, sans déploiement.
