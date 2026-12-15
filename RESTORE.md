# Restaurer Stream Screen

## Windows (émetteur)

Référence disponible : CPython 3.11.8 Windows x64. GPU NVENC/AMF optionnel ; le mode x264 permet un essai CPU. Le verrou de dépendances décrit les versions installées observées le 15 décembre 2026 et leurs dépendances transitives ; il ne constitue pas un build validé sur une machine vierge.

```powershell
git clone https://github.com/Mister-Obat/Stream-Screen-Raspberry.git
cd Stream-Screen-Raspberry
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-windows.lock.txt
# Seulement si aucune configuration locale ne doit être conservée :
Copy-Item stream_config.example.json stream_config.json
.\.venv\Scripts\python.exe StreamScreen.pyw
```

Le lancement Python explicite évite de dépendre de l'association Windows des fichiers `.pyw` utilisée par `start.bat`. Renseigner les paramètres Pi dans l'interface : adresse IP, utilisateur, mot de passe SSH et chemin du récepteur. L'exemple désactive la mémorisation. Ne pas écraser une configuration existante. Le mot de passe mémorisé par le logiciel est obfusqué, pas chiffré de manière sûre. Le mot de passe par défaut du programme est public : remplacer le mot de passe du compte Pi s'il est encore utilisé. Conserver `stream_config.json` uniquement dans une sauvegarde privée si nécessaire.

## Raspberry Pi (récepteur)

Système Linux avec bureau graphique, Python 3 et PyAV/pygame. Le verrou du récepteur reprend les versions observées sous Windows ; leur disponibilité ARM et leur fonctionnement Pi restent à valider. Installer les paquets système PyAV listés dans le README, puis dans un environnement virtuel :

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-receiver.lock.txt
# Copier stream_receiver.py et adapter l'adresse de l'émetteur :
.venv/bin/python stream_receiver.py 192.0.2.1
```

Pour le lancement depuis l'interface Windows : SSH actif, session graphique ouverte et chemin du récepteur correct. Les commandes SSH démarrent/arrêtent des processus et peuvent copier le récepteur ; vérifier les réglages avant utilisation. Pas de base de données, migration, seed ni compte cloud nécessaire.

## MediaMTX et ressources

`mediamtx.exe` est exclu (30 448 640 octets localement). Le code cible **MediaMTX v1.9.1 Windows AMD64** : [archive officielle](https://github.com/bluenviron/mediamtx/releases/download/v1.9.1/mediamtx_v1.9.1_windows_amd64.zip). Archive annoncée à 14,8 Mo sur la [liste officielle des ressources v1.9.1](https://github.com/bluenviron/mediamtx/releases/expanded_assets/v1.9.1), vérifiée sans téléchargement. Extraire `mediamtx.exe` à la racine, garder `mediamtx.yml` versionné et les avis de licence de la distribution. Le téléchargement automatique du logiciel utilise cette même URL. La version effective du binaire local n'a pas été exécutée ni attestée. Ne pas télécharger un binaire Linux pour l'émetteur Windows. Le helper peut tuer toutes les instances MediaMTX lors du démarrage/arrêt.

Les images sources `Images/Stream3.png`, `Images/stream4.png`, l'icône et les deux captures de présentation sont versionnées. Aucun modèle IA ni média externe indispensable identifié. Caches, logs, raccourcis et environnements Python sont régénérables et exclus ; la configuration privée doit être sauvegardée séparément si l'on souhaite retrouver les paramètres personnels.

## Validation et limites

Contrôles sans capture ni réseau distant : compilation syntaxique des sources, cohérence des dépendances verrouillées, import des modules sans lancement de l'interface depuis un export propre. Vérifier ensuite sur matériel : capture Windows, flux H.264 TCP port 5000, serveur RTSP local 8554, navigateur WebRTC port 8889, arrêt et reconnexion. La découverte UDP présente une divergence de ports documentée dans `ai-manifest/architecture.md` ; privilégier l'IP explicite avant diagnostic. Le flux audio et les promesses de latence ne sont pas validés. Pas de suite de tests automatisée existante identifiée.

Aucun pilote d'écran virtuel n'est nécessaire pour partager un moniteur existant ; l'option du README reste facultative. Le README annonce AGPL-3.0 mais aucun fichier LICENSE n'est présent dans l'historique courant : texte de licence à régulariser par le propriétaire.

## Historique public

D'anciens commits contiennent une configuration SSH personnelle. Ils sont conservés sans réécriture selon la demande. Vérifier et remplacer tout ancien mot de passe encore utilisé ; retirer un fichier de la version courante ne retire pas ses anciennes versions publiques. Aucune valeur de configuration privée ne figure dans cette notice.
