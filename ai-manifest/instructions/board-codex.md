# Raccorder les pôles à leurs fils

Le [chef](chef-board.md) garde le fil du pilote, synthétise et sollicite les accords. Un fil persistant par responsable dans « Projet · Board ». Un renfort ponctuel rend la main après son lot. Un fil hérité conserve son contexte.

## Vérifier les moyens et les autorisations

Lire [Opérer](outils.md). Adapter ces exemples Codex aux outils, paramètres, conditions et valeurs observés dans la session. Respecter les restrictions locales sur le modèle, l’effort, la délégation et les écritures. Ne jamais emprunter les identifiants d’un autre projet.

Vérifier que le pilote a explicitement demandé les fils et autorisé les échanges si l’hôte l’exige. En cas de manque, poursuivre le travail local et demander la seule autorisation nécessaire.

**Demande complète du pilote**

> Tu es le chef de Board du projet. Vérifie le Board, crée-le s’il manque et complète-le si nécessaire. Je t’autorise à créer et regrouper les sous-chats de ses responsables dans ce projet et à leur transmettre les missions du Board. Réutilise les fils existants.

## Appels séparés pour un projet local dans Codex

1. Appeler `mcp__codex_app__list_projects({})`. Faire correspondre la racine absolue et l’hôte. Lire `Board/direction/fils.local.json` s’il existe. Utiliser `mcp__codex_app__list_threads({mode:"recent",limit:50})` pour retrouver les sections. Si besoin, paginer avec `{mode:"history",hostId,cursor,archived}`. Vérifier chaque candidat par `mcp__codex_app__read_thread({hostId,threadId,includeTurns:false})` (dossier, rôle, modèle, effort). Un titre tronqué ou une liste partielle ne justifie pas un doublon.
2. Créer uniquement les éléments manquants et autorisés, après la fiche. Réutiliser la section trouvée. Tester d’abord un seul pôle. Omettre les réglages non prescrits. `prompt` est le message ci-dessous adapté au rôle.

```js
await tools.mcp__codex_app__create_sidebar_section({name: projet + " · Board"})
await tools.mcp__codex_app__create_thread({
  target: {type:"project", projectId, environment:{type:"local"}},
  title: projet + " · " + fonction + " · " + nom,
  prompt, model, thinking
})
await tools.mcp__codex_app__move_thread_to_sidebar_section({hostId,threadId,sectionId})
```

3. Lire `sectionId`, `threadId` et `hostId` dans chaque réponse avant de poursuivre. Pour un seul hôte, conserver localement `{"section":"…","hostId":"…","fils":{"qualite":"…"}}`. Relire l’état réel après erreur ou interruption. Reprendre le classement d’un fil déjà créé sans le recréer.
4. Pour une relance autorisée, appeler `mcp__codex_app__send_message_to_thread({hostId,threadId,prompt,model,thinking})`, puis `mcp__codex_app__wait_threads({targets:[{hostId,threadId}]})`. Lire les réponses et vérifier les livrables avant synthèse. Si l’hôte ne gère pas les fils, utiliser les [dossiers et mandats écrits](board-espace.md). Signaler les raccordements non vérifiés. Ne jamais demander au pilote de relayer un message. Une note rédigée ne prouve ni envoi ni réponse.

## Message de création ou de reprise

> Lis AGENTS.md à la racine, les deux index, les consignes locales, Board/README.md et Board/{id}/index.md. Tu es {nom}, responsable de {fonction}. Résultat {objectif}. Sources {liens}. Écriture {périmètre}. Suis `ai-manifest/instructions/board-responsable.md` avant chaque réponse. Actualise ta documentation sans relance dans ce périmètre. En cas de doute, demande au chef. Remets-lui preuve, objection, limite, prochaine initiative mesurable et référence actualisée ou point à transmettre. Arrêt {critère}. Reste dans ce mandat et ce fil.
