# Installer le Board et transmettre le travail

Le [chef](chef-board.md) préserve les usages et complète les seuls manques autorisés. Créer `Board/direction/` (un seul rédacteur), puis `Board/<id>/` par pôle. Avant le fil, lier dans la [fiche du responsable](board-responsable.md) le contrôle de reprise. Confier l’entretien autonome de sa documentation dans les droits reçus.

## Construire un espace utilisable

- `Board/README.md` donne le but commun, le pilote, le fil de direction, l’annuaire par domaine, les liens vers les responsables et leurs travaux, les consignes de reprise et le tableau.
- `Board/direction/index.md` présente la priorité et les mandats. Pour chaque mandat, noter identifiant, question, état, responsable, relecteur, preuve liée, limite, prochaine action et décision attendue. États possibles — proposé, confié, remis, à arbitrer, clos.
- `Board/direction/coordination.md` fixe délégation, transmission des décisions, droits, limites et reprise des fils. Y lier le [circuit commun](chef-board.md) depuis le bon chemin relatif.
- `Board/direction/poles.json` contient une liste de responsables. Identifiants courts et stables en minuscules ASCII, chiffres et tirets. Le champ `file` désigne la première note sans extension.

```json
[{"id":"qualite","name":"Lou","title":"Qualité","group":"Technique","file":"parcours"}]
```

- `Board/qualite/index.md` donne la [personnalité et le mandat](board-roles.md), les sources, objectifs, limites, relais, dossier exclusif, travail lié et prochaine initiative. `Board/qualite/parcours.md` est sa première note. Ranger chaque renfort sous son responsable. Garder les études, créations, budgets, prototypes, scripts d’essai, caches et sorties dans leur pôle.
- Préserver les [raccordements locaux des chats](board-codex.md). Avant toute donnée privée, exclure de Git et du tableau `direction/fils.local.json`, `prive/`, `cache/` et `temp/` via `Board/.gitignore` ou l’équivalent local. Ne stocker aucun secret. Une exclusion Git ne protège pas les accès.
- Actualiser la [vue interne](board-tableau.md). Lier la coordination et le périmètre des pôles depuis l’index local. Dans le manifeste, garder les décisions durables, leurs raisons et les liens de preuve. Le produit, son code intégré et ses tests officiels restent dans leurs chemins, sur mandat distinct.

## Échanges internes

La direction confie un résultat, les droits et un critère d’arrêt. Le responsable choisit sa méthode, vérifie et remet preuve, objection, limite et références actualisées. Le chef transmet les éléments utiles au relecteur, compare les avis et répond au pilote dans le fil de direction. Utiliser les fils autorisés ou les fiches accessibles. Le tableau est une vue facultative, sans envoi ni approbation.

## Première passe

Faire traiter par chaque responsable une question courte sur une source du projet. Si aucun fil n’est disponible, rédiger soi-même une première analyse attribuée à la direction et indiquer les postes en attente. Chaque note distingue fait sourcé, proposition, limite et prochaine initiative mesurable. Faire suivre au moins une preuve à un autre pôle pour relever un désaccord ou une dépendance. Ne jamais inventer un test, un avis reçu ou une validation.

## Relève

Appliquer le [contrôle avant réponse](board-responsable.md) dès qu’une information durable apparaît. Lier le résultat daté depuis la fiche. Vérifier les décisions, leur portée, leur source, la règle remplacée et les relais. Tester la reprise sans fil depuis l’entrée, les liens, l’unicité des dossiers et la séparation privé/public.
