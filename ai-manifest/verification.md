# Contrôler une diffusion ou chercher une panne

La lecture documentaire ne déclenche ni GUI, ni serveur, ni SSH. Aucun banc automatisé, lint ou typage configuré n’a été identifié à la racine ; les scripts de [debug_tools](../debug_tools/) sont des aides manuelles, pas une suite réussie attestée.

## Écran noir ou connexion impossible

1. Identifier le parcours : TCP Pi ou WebRTC. Lire [architecture](architecture.md) puis la source concernée ; vérifier réglages, écran choisi, état streaming et messages de la console.
2. Pi : contrôler disponibilité du récepteur et port 5000, IP explicite si découverte incertaine ; examiner logs locaux/SSH seulement avec autorisation d’opération. La constante UDP divergente est une piste, pas un diagnostic établi.
3. Web : contrôler activation MediaMTX, publication RTSP 8554, URL navigateur 8889 et compatibilité H.264. Lire les journaux ciblés sans collecter de secrets. L’existence du binaire ne garantit ni son fonctionnement ni l’ouverture des ports.
4. Saturation/latence : comparer FPS capture/encode, tailles de files, pertes TCP et RTSP, débit et résolution. Ne pas appliquer au RTSP la politique de suppression TCP sans vérifier la continuité temporelle.

## Vérification après changement autorisé

Préparer les contrôles adaptés au module, puis sur matériel autorisé : TCP affiche une image mobile et statique, changement de résolution/codec, reconnexion Pi, WebRTC simultané, arrêt propre et absence de processus orphelin. Consigner matériel, versions, réseau, FPS, pertes et latence mesurée ; aucun seuil chiffré de succès validé n’a été retrouvé. Vérifier les effets SSH avant les commandes d’arrêt ou mise à jour.

Aides présentes : [bench_encoder.py](../debug_tools/bench_encoder.py), [debug_monitors.py](../debug_tools/debug_monitors.py), [dummy_client.py](../debug_tools/dummy_client.py). Leur nom ne prouve pas une exécution sans effet ; lire le script avant de l’utiliser.

Réception documentaire du 14 décembre 2026 : liens et synchronisation contrôlés séparément ; aucune mesure de latence, capture, diffusion, dépendance installée ou connexion Pi. Pistes à confirmer : arrêt 20/300 s, découverte UDP, requests manquant, capacité audio et promesses Zero-Copy. Aucune nouvelle décision produit n’est prise.

## Sauvegarde du 15 décembre 2026

Export propre de l’index Git contrôlé sans stream_config.json ni mediamtx.exe : compilation des fichiers Python et du point d’entrée .pyw, imports de modules.config, modules.gui, modules.core, modules.networking, modules.stream_encoder et stream_receiver réussis avec Python 3.11.8 Windows. Versions des 23 dépendances Windows et des 3 dépendances récepteur comparées aux paquets installés ; liens Markdown locaux valides. Aucun lancement GUI, capture, diffusion, SSH ou téléchargement de dépendances. Ce contrôle réutilise les paquets locaux et ne valide pas leur installation vierge ni le matériel Pi/GPU. Voir [restauration](../RESTORE.md).
