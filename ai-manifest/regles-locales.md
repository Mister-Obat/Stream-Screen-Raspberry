# Règles locales préservées

Portée : tout travail dans Stream Screen. Source : anciennes entrées racine AGENTS.md et .claude.md, identiques, sauvegardées avant synchronisation. Les anciennes règles génériques de navigation sont remplacées par le socle commun.

- Priorité : correction, vérifiabilité, vitesse puis élégance. Réfléchir avant de coder ; préférer une solution éprouvée, robuste, maintenable et les bibliothèques déjà présentes. Justifier toute dépendance nouvelle.
- Pas d’hypothèse cachée ; limiter à une question si doute. Pas d’abstraction ni d’optimisation prématurées ; lisibilité avant astuce. Supprimer le code mort dans la portée autorisée, pas de code jouet sauf demande ; signaler les incertitudes.
- Exécuter les contrôles pertinents avant clôture et corriger les blocages ; signaler les checks inexistants, non configurés ou impossibles. Relire un fichier important avant édition si doute ou session longue, et relire le résultat après changement sensible.
- Si une sortie semble tronquée ou incohérente, relancer une lecture ciblée. Lors d’un renommage, examiner types, chaînes, imports dynamiques, réexports, tests et mocks.
- Ne pas lire les fichiers ouverts dans l’IDE sauf demande explicite ; lire les sources du dépôt utiles à la tâche. Commencer par l’index puis les fiches concernées.
- Ancienne permission : worktrees autorisés pour paralléliser ; ancien emplacement parent/projet-agent-01, etc. Cette convention est historique : une instruction de session imposant un autre emplacement prévaut.

Aucune règle spécifique de client ni exigence locale d’approbation retrouvée. La présente mission n’autorise aucun changement du programme.
