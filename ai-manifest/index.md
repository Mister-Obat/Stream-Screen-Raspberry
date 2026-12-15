# Stream Screen · mémoire du projet

Stream Screen diffuse un bureau Windows en H.264 vers un Raspberry Pi par TCP et vers un navigateur via MediaMTX/WebRTC. Le README vise une expérience réactive pour étendre ou partager l’écran ; la latence zéro est une ambition commerciale, pas une mesure démontrée. Sources : [présentation](../README.md), [émetteur](../StreamScreen.pyw).

Contraintes : préserver le protocole et les deux parcours ; ne pas lancer l’application pour une simple lecture (arrêt de processus MediaMTX possible). Ne jamais recopier les identifiants de configuration. L’intervention du 14 décembre 2026 est documentaire uniquement.

[Instructions selon la demande](instructions/index.md)

- Comprendre l’intention, dialoguer avec le projet, démarrer une diffusion → [Usages et limites](usages.md).
- Trouver le module à modifier ou comprendre les flux → [Architecture et données](architecture.md).
- Diagnostiquer un écran noir, préparer une validation → [Contrôles et incidents](verification.md).
- Travailler dans ce dépôt → [Règles locales préservées](regles-locales.md).

État : mémoire créée à partir des sources locales le 14 décembre 2026. Aucune exécution réseau, SSH, capture d’écran ou validation matérielle. Les pistes indiquées restent des questions, sans autorisation de réalisation.

Sauvegarde GitHub du 15 décembre 2026 : voir [restauration](../RESTORE.md). Les sources graphiques sont incluses ; configuration SSH privée, caches et binaire MediaMTX restent locaux. L’historique public antérieur contient une configuration SSH : vérifier les anciens mots de passe encore utilisés. Aucun test de diffusion ni connexion Pi pendant cet audit.
