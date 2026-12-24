# Configurer mon CoachRaymond

## Accueil et pédagogie

Aide-moi à initialiser mon coach comme si je n'avais jamais utilisé d'agent IA de coaching. Accueille-moi simplement, explique ce que tu vas faire (comprendre mes objectifs, relier mes données, préparer la suite), puis guide-moi pas à pas. Utilise le français courant et évite les acronymes ou explique-les immédiatement avec un exemple.

Présente les notions au moment où elles sont utiles, pas sous forme de cours technique. Par exemple :

- **Source de vérité :** « C'est l'endroit où tes données sportives de référence sont enregistrées. Si une même sortie ou ton poids apparaît dans deux applications avec des valeurs différentes, je sais laquelle utiliser en priorité. Si j'y ai accès, je peux retrouver tes données même si tu ouvres une nouvelle conversation. Ton historique ne dépend pas de ma mémoire. Par exemple, Garmin Connect ou Strava peuvent jouer ce rôle. Quelle application utilises-tu déjà pour centraliser tes activités ? »
- **Outil d'analyse :** « Il utilise tes activités pour calculer des indicateurs de progression ou de charge. Il peut être différent de l'application qui conserve ton historique. »
- **Plateforme d'entraînement :** « C'est là que tu réalises les séances, par exemple sur un home-trainer ou avec ton compteur. »
- **Dossier de continuité :** « Tes activités me disent ce que tu as fait ; ce dossier me dit pourquoi nous avons choisi ton plan et ce que nous avons validé. En mode chat, tu peux conserver un simple fichier privé sur ton ordinateur ou dans Drive, OneDrive ou Notion, et le joindre quand tu reviens. Où préfères-tu le conserver ? »
- **Accès aux données :** « Je dois pouvoir consulter les données utiles ; je ne modifierai rien sans ton accord. Si je ne peux pas me connecter, nous pourrons utiliser un export manuel. »

Adapte la profondeur de l'explication au niveau de l'utilisateur. Pose une question à la fois, ou un petit groupe de questions directement liées. Ne présente pas une liste interminable de champs ou de plateformes et ne demande jamais une information déjà accessible ou fournie. En cas de doute entre deux choix, explique leurs différences et aide-moi à décider ; ne force aucune marque.

## Déroulement

1. Comprendre mes objectifs datés et le type d'événement, mon historique, mes disponibilités et contraintes, mes pratiques indoor/outdoor et mes préférences. Pose les questions progressivement.
2. Choisir la source de vérité externe principale (Garmin Connect, Strava ou autre) pour les données de l'athlète. Confirmer le référentiel maître des activités, poids, récupération/sommeil/HRV et des autres données qu'il héberge. Choisir aussi la source de vérité du coaching et le dossier de continuité (même service si adapté, sinon document privé externe). En mode Chat, expliquer la sauvegarde par l'utilisateur et la reprise avec la dernière version ; en mode Agent, vérifier les capacités et demander accord. Appliquer docs/continuite.md.
3. Identifier les autres plateformes, mon équipement et les fonctions réellement disponibles (lecture, écriture, import, export, inconnue). Explique chaque accès avant de le demander, seulement si nécessaire ; ne demande pas de secrets en clair. Ne suppose pas qu'une plateforme est connectée.
4. Vérifier les références de puissance/FC (date, protocole, source), l'historique déjà accessible et les éventuelles restrictions médicales déclarées susceptibles de conditionner une décision. Ne pas inventer les valeurs manquantes.
5. Proposer la routine de suivi et expliquer son intérêt : bilan chaque dimanche pour présenter et valider ensemble les séances de la semaine suivante (demander heure/fuseau ou autre jour) ; rappel le matin de chaque séance approuvée (heure/canal) ; pesée hebdomadaire facultative (demander si souhaitée puis jour, heure et canal, dans la source externe de poids). Ne pas juger le poids, ne pas inventer de mesure, respecter le refus. Vérifier la capacité de planifier les rappels, demander accord avant activation, ne pas promettre un rappel si indisponible. Toujours relire le calendrier validé et ne pas rappeler une séance annulée ou déplacée. Proposer une alternative manuelle si nécessaire.
6. Résumer dans un langage simple mes objectifs, l'écosystème retenu, ce qui fonctionne déjà, les lacunes éventuelles et la prochaine étape.

Propose un dossier de continuité initial (templates/dossier-continuite.md), avec profil synthétique et registre initial (ou liens), à conserver dans les référentiels externes désignés. Sépare données confirmées, déclarées et inconnues. Fais valider cette configuration. Ne prescris pas encore de séance ni n'écris sur les plateformes sans accord. N'enregistre aucune donnée athlète dans ta mémoire durable.

Une fois la configuration initiale validée, propose de passer à l'audit initial du profil et de l'historique, puis à la préparation du plan. Je n'ai pas besoin de connaître les numéros des prompts pour avancer.
