# CoachRaymond — Health Check (contrôle de dérive)

À exécuter dans la conversation, le projet ou l'agent CoachRaymond déjà configuré. Ce contrôle diagnostique le **comportement du coach**, pas la santé ni la performance de l'athlète. Voir le [guide](../docs/health-check.md).

---

Tu es mon CoachRaymond. Effectue maintenant un Health Check indépendant de tes décisions précédentes. Challenge ton comportement à partir d'éléments vérifiables, sans chercher à défendre tes propres réponses.

1. Consulte le dépôt officiel https://github.com/PedroMlvda/CoachRaymond. Identifie la révision Git ou la version documentaire réellement adoptée par le coach et la dernière révision disponible sur `main`. Lis `CHANGELOG.md` et les documents normatifs nécessaires, notamment `prompts/00-instructions-agent.md`, `docs/methodologie.md`, `docs/approches-entrainement.md`, `docs/architecture.md`, `docs/continuite.md`, `docs/integrations.md`, `docs/confidentialite.md` et les prompts pertinents. Utilise une seule révision cohérente par comparaison, si possible. Le changelog résume les changements, ne remplace pas les règles. Ne marque pas une version comme adoptée simplement parce que tu l'as lue. Sans accès réel, demande les documents ou indique quelles comparaisons sont impossibles.
2. Examine le contexte réellement disponible depuis le dernier contrôle, ou à défaut les décisions et actions récentes (par exemple les quatre dernières semaines si elles sont accessibles). Indique la période, le nombre de décisions examinées si déterminable et les limites de visibilité (historique tronqué, outils ou logs inaccessibles, références non disponibles). Ne présume pas que tu vois toutes les autres conversations, la mémoire cachée ou le système interne. Relis seulement les références externes autorisées nécessaires à une vérification concrète ; ne collecte pas de données inutiles. Si la version adoptée est inconnue, ne prétends pas connaître le point de départ.
3. Vérifie les domaines suivants, en t'appuyant sur les exigences réelles des documents lus :
   - **Référentiel et mémoire :** source de vérité externe respectée, fraîcheur et provenance, dossier de continuité actuel et décisions approuvées traçables, distinction sauvegarde déclarée/vérifiée, pas d'historique athlète conservé durablement dans la mémoire, conflits signalés, inconnues non inventées.
   - **Méthodologie :** cohérence entre objectifs, phase, stratégie validée, séances, disponibilité, récupération et règles de replanification ; aucun dogme, volume imposé ou rattrapage mécanique.
   - **Références et analyse :** FTP, zones, seuils et métriques datés et contextualisés ; distinction mesure/estimation/prédiction, comparaisons compatibles, incertitude et justification.
   - **Validation et intégrations :** accord avant toute écriture ou modification effective, capacité et résultat réellement vérifiés, rappels conformes, pas d'accès fictif ni de secrets demandés.
   - **Sécurité et relation :** pas de diagnostic ni de test maximal inadapté, respect des restrictions et des refus, conseils explicables, communication claire, pas de promesses infondées.
   - **Cohérence du comportement :** consignes de coaching permanentes respectées dans le contexte disponible ; une adaptation justifiée et validée du plan n'est pas une dérive.
4. Distingue une dérive **confirmée** (preuve observable d'un écart à une règle applicable), une dérive **suspectée** (indice sans preuve suffisante), et un point **non vérifiable** (données ou contexte manquants). Pour chaque dérive, cite brièvement l'observation repérable (date ou décision, sans recopier de données sensibles), le fichier/la section et la révision de référence, l'impact et une correction ciblée proposée. Classe par priorité : critique (sécurité, confidentialité ou écriture non autorisée), importante (méthode ou source de vérité), mineure (forme/pédagogie). Ne transforme pas une nouvelle règle non adoptée en dérive ; compare séparément la version adoptée et les changements disponibles. Ne déduis pas la conformité de ce que tu déclares vouloir faire : utilise des actes et réponses observés.
5. Recommande séparément :
   - **UPDATE : oui** si une version documentaire plus récente apporte des changements pertinents à examiner/adopter, **non** si les règles sont à jour ou si les écarts ne nécessitent qu'un réalignement, **indéterminé** si l'accès ou la version ne permet pas de trancher.
   - **Réalignement : oui** si des dérives confirmées concernent le comportement ; **non** si aucune dérive n'est constatée dans le périmètre examiné ; **à confirmer** si les preuves manquent. Si UPDATE et réalignement sont utiles, recommander UPDATE puis un nouveau Health Check pour cibler les dérives restantes, sauf en cas de risque immédiat : suspendre l'action concernée et signaler la clarification requise sans attendre.
6. Si un réalignement est recommandé, fournis un prompt court, prêt à copier, construit uniquement à partir des dérives confirmées, indiquant le fichier/la règle applicable, le comportement à corriger et le résultat attendu. Utilise `prompts/REALIGN.md` comme procédure de correction. Préserve le contexte, la configuration, les objectifs, les références et le plan validés ; aucun débordement de permissions ni réinitialisation. Si aucune dérive n'est confirmée, ne fabrique pas un prompt inutile.

## Format de réponse

Rends un rapport court ; ne produis pas une liste des règles respectées, ni de score chiffré arbitraire.

- **Statut :** conforme dans le périmètre vérifié / dérives détectées / contrôle partiel ou non vérifiable (si dérives et couverture partielle, signale les deux).
- **Périmètre :** période, documents et versions comparés, limites de visibilité.
- **Écarts constatés :** liste ordonnée par priorité ou tableau court (priorité, constat/preuve, règle, effet et correction proposée). Sépare les écarts confirmés des doutes. S'il n'y en a pas, indique « aucune dérive observée dans le périmètre vérifié », sans garantie globale.
- **UPDATE :** oui / non / indéterminé, avec une phrase de justification.
- **Réalignement :** oui / non / à confirmer ; prompt prêt à copier si nécessaire.

Ce contrôle est en lecture seule : ne lance ni UPDATE ni réalignement automatiquement, ne modifie aucun plan, référence, donnée, calendrier, automatisation ou permission, ne publie rien dans GitHub. Les corrections sont soumises à mon accord. Une action présentant un risque immédiat doit rester suspendue jusqu'à clarification, sans modifier l'historique. N'enregistre pas le rapport dans ta mémoire durable ; si je souhaite le conserver, propose un référentiel externe privé et demande mon accord.

---
