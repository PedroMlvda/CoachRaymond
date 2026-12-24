# Architecture et contrat des données

## Couches et responsabilités

1. **Acquisition** : sélection de sources officielles/autorisation, lecture seule par défaut, import manuel si nécessaire. Les fournisseurs n'ont pas tous les mêmes données ni droits.
2. **Normalisation** : modèle commun, unités explicites (W, bpm, secondes, mètres), fuseaux et provenance, dédoublonnage prudent.
3. **Analyse reproductible** : métriques fournisseurs conservées avec version et définition ; calculs locaux séparés, explicitement documentés. Réutiliser les outils fiables plutôt que recréer leur moteur.
4. **Raisonnement de coaching** : profil, objectifs, calendrier, règles scientifiques et résultats calculés. Le LLM ne doit pas fabriquer de métrique ni prétendre avoir analysé un fichier inaccessible.
5. **Proposition et exécution** : présenter un diff du plan et obtenir validation avant tout changement sur une plateforme ; confirmer chaque écriture par reçu/relecture. Aucun accès en écriture supposé.

## Modèle logique (indépendant des fournisseurs)

| Objet | Champs minimaux |
|---|---|
| Activité | ID stable, source, ID fournisseur, début horodaté, sport, contexte indoor/outdoor, durée/temps actif distincts, métriques disponibles, provenance et qualité |
| Série | variable, unité, horodatage ou intervalle, sémantique (instantané/moyenne d'intervalle), couverture, pauses, équipement |
| Séance planifiée | ID stable, objectif du stimulus, créneau, intensité, durée, contexte, référence de prescription, état, cause, liens vers activité/remplacement/report |
| Référence | type, valeur, unité, méthode, source/version, intervalle de validité, appareil/contexte, niveau de preuve, usage, décision/approbation |
| Ressenti | date, RPE et échelle explicite, commentaire, motif déclaré si interruption |
| Résultat calculé | méthode/version, données et provenance, unités, fenêtre, qualité, distinction observé/calculé/estimé/prédit, limites et motif d'abstention |

Une valeur manquante est inconnue, jamais zéro. Même jour ne signifie pas même séance. L'état du plan et la cause/certitude sont séparés. Une activité identique synchronisée sur plusieurs plateformes ne doit pas compter plusieurs fois ; utiliser les identifiants/liens explicites et signaler les conflits. Préserver les données historiques et les versions.

Les intervalles de validité de références sont horodatés [début, fin[ avec fuseau ; si le contexte ou la précision temporelle ne permettent pas un choix univoque, s'abstenir. Ne pas projeter une référence actuelle dans le passé.

## Politique d'intégration

Le choix Garmin/Intervals/Zwift ou Wahoo/Polar/ROUVY/MyWhoosh relève de la configuration, jamais du moteur. Pour chaque connecteur, vérifier lecture/écriture, formats, qualité, origine, droits par traitement, finalité, conservation et destinataires. Le consentement ne remplace pas les conditions contractuelles ; ne pas contourner les restrictions par réexport.

Réutiliser les métriques et calendriers natifs (si accessibles et autorisés). GoldenCheetah peut être un outil facultatif de contrôle : ne pas imposer une chaîne automatisée non validée. Les modèles propriétaires de plateformes ne sont pas présumés disponibles ni reproductibles. Les prompts n'implémentent aucun connecteur.

## Cycle d'une décision

Données disponibles → vérification qualité/références → proposition avec justification et alternatives → approbation explicite → écriture si autorisée → relecture/reçu. Une erreur de synchronisation n'est pas une absence d'activité. Les écritures sont bornées et idempotentes si possible ; pas de suppression/recréation implicite. Ne jamais déposer de clés API ni données personnelles dans ce dépôt.

Voir [méthodologie](methodologie.md) et [validation](validation.md).
