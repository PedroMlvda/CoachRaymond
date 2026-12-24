# Intégrations sportives — possibilités et limites

État documentaire vérifié le 24 décembre 2026 ; les offres, droits et API peuvent évoluer. CoachRaymond ne fournit pas de connecteur exécutable. Il faut vérifier les fonctions réellement disponibles dans l'environnement de l'utilisateur.

## Deux modes à distinguer : Chat manuel et Agent connecté

**Mode Chat (conversation seule, sans outil d'intégration) :** une conversation ChatGPT gratuite peut suivre les prompts et analyser les exports de données fournis par l'utilisateur (sous réserve des limites d'utilisation). Les exports manuels sont nécessaires : l'utilisateur récupère les activités et mesures pertinentes dans ses plateformes, transmet les fichiers au coach, puis reporte les séances validées dans son calendrier externe et sauvegarde le dossier de continuité privé (fichier local, Drive, OneDrive, Notion ou équivalent). Voir [procédure manuelle](continuite.md). Il n'y a ni synchronisation API automatique ni rappel autonome garanti. Ni la lecture d'un dépôt GitHub ni un prompt ne suffisent à créer un accès authentifié à vos comptes sportifs.

**Mode Agent connecté (ou environnement disposant d'outils équivalents) :** pour une lecture ou une écriture automatisée via API, il faut un environnement muni d'un outil ou connecteur compatible, configuré et autorisé. Un agent Dot, OpenClaw ou Hermes peut être candidat selon son environnement et ses outils ; le nom de l'agent ne garantit pas sa compatibilité. La documentation OpenAI sur les connexions MCP personnalisées indique une disponibilité sur ChatGPT Business et Enterprise/Edu sur le web. Les applications et plugins publiés ont leurs propres conditions d'accès ; aucun connecteur Garmin Connect ou Intervals.icu directement utilisable depuis ChatGPT gratuit n'a été vérifié ici.

- [OpenAI — ChatGPT Free Tier FAQ](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq)
- [OpenAI — connexions MCP personnalisées](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
- [OpenAI — apps dans ChatGPT](https://help.openai.com/en/articles/11487775-connectors-in-chatgpt)

## Garmin Connect — API personnelle officielle

Garmin propose une **Personal API** pour l'accès individuel et non commercial à ses propres données Garmin Connect. L'utilisateur génère une clé dans les paramètres Garmin Connect Web puis un jeton d'accès OAuth2 de durée limitée. Garmin décrit un accès en lecture aux données d'activité (JSON et FIT) et de santé, ainsi qu'aux données de santé féminine ; la couverture exacte doit être vérifiée. Les recommandations d'entraînement personnelles à partir de ces données font partie des usages envisagés par Garmin. Cette API personnelle ne garantit pas une fonction d'écriture des entraînements dans Garmin : le programme développeur pour applications multi-utilisateurs est distinct et inclut d'autres API selon l'accès.

Un connecteur ou outil sécurisé doit réaliser les appels et gérer les secrets hors du chat et du dépôt. Ne jamais coller une clé API dans une conversation ni publier des données de santé. Vérifier également les conditions d'utilisation et les paramètres de traitement des données par le service d'IA.

- [Garmin — programme développeur et accès personnel](https://developer.garmin.com/gc-developer-program/)
- [Garmin — documentation de l'API personnelle](https://developer.garmin.com/gc-developer-program/personal/personal-api/)
- [Garmin — FAQ personnelle](https://developer.garmin.com/gc-developer-program/personal/personal-faq/)

## Intervals.icu

Intervals.icu documente une API pour accéder à son compte personnel, avec une clé d'API, et prévoit OAuth pour les applications multi-utilisateurs. Les droits, les fonctions de calendrier et de séances planifiées et les restrictions de redistribution de données provenant de services tiers doivent être vérifiés. La documentation signale notamment des évolutions possibles de l'accès API aux données Garmin synchronisées : il ne faut pas présumer que toutes les données d'un fournisseur deviennent accessibles par l'API d'Intervals.icu.

- [Intervals.icu — guide API officiel](https://forum.intervals.icu/t/api-access-to-intervals-icu/609)

## Choisir un mode de fonctionnement

| Mode | Fonctionnement |
|---|---|
| Manuel | Exporter les données, puis les fournir à Raymond ; reporter les décisions approuvées dans le calendrier externe. |
| Connecté en lecture | Un outil autorisé récupère les données de référence à la demande ; les écritures restent manuelles. |
| Connecté en lecture et écriture | Un outil disposant des droits nécessaires lit les données et écrit les séances approuvées, avec vérification. |
| Agent avec rappels | L'environnement doit aussi disposer d'une capacité de planification et de notification réellement testée. |

Dans tous les modes, les données restent référencées dans les sources externes. Aucun abonnement ni environnement n'est présenté comme une solution connectée validée tant que les fonctions nécessaires n'ont pas été testées.

## État de qualification

| Environnement / mode | Statut du kit | Limite |
|---|---|---|
| ChatGPT conversation/projet, exports | Possible en principe ; parcours complet non testé | Données et dossier transmis manuellement |
| Dot, OpenClaw, Hermes ou autre agent équipé | Candidats ; intégrations non testées ici | Vérifier API, droits, outils, lecture/écriture et rappels séparément |
| Chat sans outil d'intégration | API automatique non disponible dans ce mode | Exports et sauvegarde manuelle |

Une fonction ne devient « testée » qu'avec un résultat daté indiquant environnement, modèle/version, révision du kit, outils, fonctions, résultat et limites. Voir [validation](validation.md) et [fiche d'essai](../tests/fiche-essai.md).
