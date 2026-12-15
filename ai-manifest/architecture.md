# Où passent l’image et les commandes ?

Faits observés par lecture statique le 14 décembre 2026, sans import ni lancement.

- [StreamScreen.pyw](../StreamScreen.pyw) crée StreamApp et configure sender_debug.log en écrasement ; [start.bat](../start.bat) fixe le dossier courant à la racine.
- [gui.py](../modules/gui.py) : CustomTkinter, réglages, console, orchestration, SSH Paramiko (lancement, arrêt, copie du récepteur, logs Pi). Ces commandes ont des effets réels distants, à réserver à une demande d’opération.
- [core.py](../modules/core.py) : boucle capture/encodage, files TCP/RTSP, contrôle de saturation et statistiques. [custom_utils.py](../modules/custom_utils.py) : moniteurs, capture, buffers, métriques.
- [stream_encoder.py](../modules/stream_encoder.py) : PyAV H.264 ; choix auto/NVENC essaie h264_nvenc puis h264_amf, sinon libx264. Les PTS monotones et paramètres baseline/extradata portent des commentaires de corrections de stabilité RTSP : les préserver lors d’une retouche.
- [networking.py](../modules/networking.py) : TCP applicatif, longueur big endian sur 4 octets puis paquet H.264 ; mode compatibility envoie les octets bruts. Publication RTSP vers `rtsp://127.0.0.1:8554/stream` et files distinctes.
- [stream_receiver.py](../stream_receiver.py) : réception, décodage PyAV et affichage pygame en threads ; port TCP 5000. Découverte UDP annoncée 5000 côté récepteur contre constante UDP_PORT 5560 côté [config.py](../modules/config.py) : point à recouper avec les utilisations effectives avant correction.
- [rtsp_helper.py](../modules/rtsp_helper.py) gère MediaMTX ; l’exécutable est présent mais sa version réelle n’a pas été lancée/vérifiée. URL de téléchargement codée v1.9.1 Windows AMD64, pas une preuve de version du binaire. Démarrage peut tuer toutes les instances mediamtx, télécharger si absent et écrire la configuration : ne pas invoquer pour un audit documentaire.

## Configuration et dépendances

[config.py](../modules/config.py) définit l’état partagé et charge/sauvegarde stream_config.json relatif au dossier courant : résolution, codec, FPS, débit, paramètres audio et destination SSH. Ce JSON peut contenir des informations privées : exclu de la collecte. Le mécanisme local du mot de passe est une obfuscation réversible XOR/base64, pas un coffre sécurisé ; ne jamais déchiffrer ni recopier sa valeur.

[requirements.txt](../requirements.txt) déclare mss, numpy, opencv-python, dxcam, customtkinter, paramiko, pillow, av, psutil sans versions. `rtsp_helper.py` importe aussi requests, ajouté à cette liste lors de la sauvegarde du 15 décembre 2026. Les fichiers requirements-windows.lock.txt et requirements-receiver.lock.txt décrivent les versions locales observées ; la restauration matérielle reste à valider (voir RESTORE.md). Paramètres audio présents ne prouvent pas à eux seuls un flux audio opérationnel. Stack Python 3.11 déclarée par le README ; environnement installé non attesté.
