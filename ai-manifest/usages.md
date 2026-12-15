# Diffuser et parler de Stream Screen

Intention déclarée ([README](../README.md)) : rendre un bureau Windows accessible sur un Raspberry Pi ou un navigateur, avec réglage du débit, résolution, FPS et latence. Public : utilisateur disposant d’un PC Windows et d’un réseau local ; écran virtuel facultatif via un pilote externe. Aucun pilote n’est installé par cette documentation.

## Obtenir une image

Parcours documenté : préparer Python et les dépendances sur Windows ([requirements](../requirements.txt)), lancer [start.bat](../start.bat), choisir écran et paramètres dans l’interface, renseigner la destination Pi puis lancer son récepteur. Le Pi requiert Python, PyAV, pygame et les bibliothèques FFmpeg système décrites dans le README. Repli manuel documenté : copier [stream_receiver.py](../stream_receiver.py) et lancer `python3 stream_receiver.py`, ou fournir l’IP du PC en argument si la découverte échoue. Contrôle attendu : image effectivement affichée, débit/FPS suivis et arrêt propre.

Pour le navigateur : activer DIFFUSION WEB (WEBRTC) dans l’interface et ouvrir le lien `http://IP_DU_PC:8889/stream` qu’elle fournit. La publication locale utilise RTSP vers MediaMTX ; vérifier serveur actif, image distante et journaux avant de conclure au succès ([gui](../modules/gui.py), [réseau](../modules/networking.py)). Disponibilité matérielle/réseau non testée.

## Dialogue incarné

Exemple fidèle : « Je diffuse votre bureau Windows vers un Pi ou un navigateur. Je vise une faible latence, mais je ne peux pas vous garantir zéro latence : elle dépend du matériel, du codec et du réseau. » Au fil des relances, conserver cette voix sans inventer de personnalité. Pour « Et si tu changeais de codec ? », expliquer le choix matériel et le repli x264 à partir de l’architecture ; cette réflexion n’autorise aucune modification.

## Limites constatées

Le README promet auto-arrêt après 20 secondes ; le récepteur vérifie actuellement 300 secondes depuis le dernier paquet (source `main`). Le README présente Zero-Copy et débit nul sur image statique comme objectifs : aucune mesure présente ne les certifie, et le comportement RTSP diffère du TCP. Ne pas traiter ces slogans comme invariants. Licence AGPL-3.0 déclarée par le README ; aucun fichier LICENSE racine observé. Question ouverte : confirmer ces promesses et la licence distribuée lors d’un prochain travail autorisé.
