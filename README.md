# Voxcord

<img src="native-port/voxcord.svg" width="80" height="80" alt="Logo Voxcord">

Client Discord natif pour Windows, écrit en **Rust**, avec une interface **Slint**. Il ne charge pas le site web de Discord et n’utilise ni Electron ni WebView2.

Le moteur provient de [Yapfast](https://github.com/yapfast/yapfast), sous GPL-3.0-or-later. Le portage, son identité visuelle et les corrections médias sont conservés dans [native-port](native-port/README.md). Chaque compilation fournit les sources exactes et les notices des dépendances.

> Discord n’autorise pas les clients tiers sur les comptes personnels : utiliser Voxcord comporte un risque de suspension du compte.

## Installer

Ouvre le dernier lancement réussi de [Voxcord Native](https://github.com/akaRukasu/Nova/actions/workflows/native-port.yml), télécharge l’artefact **Voxcord-Windows-Setup**, puis extrais et lance **Voxcord-Setup.exe**. La version portable et les sources sont dans **Voxcord-portable-and-source**.

L’installeur met à jour la version précédente sans perdre la connexion ni les réglages. Une première connexion affiche un QR code Discord.

## Version 0.9.0

- **Tous les sons Discord sont visibles** : ceux de chacun de tes serveurs, en appel comme hors appel, avec écoute pour toi seul. Discord réserve à Nitro le fait de jouer dans un appel les sons d’un autre serveur : ils portent un cadenas, comme dans l’application officielle.
- **Le téléphone dans l’application** : onglet « Téléphone » du panneau Soundboard, avec le QR code à scanner. Plus de navigateur sur le PC. Rien n’écoute sur le réseau tant que la télécommande est coupée.
- **Les raccourcis globaux dans l’application** : onglet « Raccourcis », avec capture des touches qui respecte le clavier AZERTY.
- **Une meilleure caméra** : débit porté de 1,5 à 2,5 Mbit/s en 720p, et image « Améliorée » (lumière, grain, netteté) ou réglée à la main, visible dans l’aperçu.
- **Un meilleur micro** : quatre rendus de voix (naturel, clair, chaud, studio) et un diagnostic de 7 secondes qui dit ce qui cloche et propose de le corriger.

## Version 0.8.0

- **Refonte graphique** : lumière d’aurore aux couleurs du thème, panneaux de verre arrondis, scène d’appel lumineuse et commandes flottantes, en gardant les repères de Discord (serveurs, salons, discussion, membres, vocal).
- **Caméras dans le bon sens** : les téléphones en portrait s’affichent en portrait et les images à l’envers sont redressées.
- **Écouter son micro en plein appel** : le bouton en forme d’oreille fait entendre soit ce que les autres reçoivent, soit le micro brut, pour savoir d’où vient un problème.
- **Une seule soundboard, dans l’application** : sons Discord, sons personnels et Myinstants dans le même panneau.
- **Partage d’écran plus léger** : une image qui ne bouge pas n’est plus réencodée, le flux ralentit quand personne ne regarde, et le plein débit revient dès que l’image change ou qu’un spectateur arrive.
- **Extensions Voxcord** : mode streamer, saisie silencieuse, liens propres, réponses sans mention, salons masqués, messages bloqués.

## Ce qui reste à confirmer

La chaîne de compilation vérifie les tests médias sur Windows, l’installation et l’ouverture de la fenêtre. L’orientation des caméras a été vérifiée dans un appel simulé ; elle reste à confirmer avec de vrais téléphones, comme l’écoute du micro, les rendus de voix et la retouche d’image sur du vrai matériel.

## Ancien client

Le code Tauri de NovaCord reste dans le dépôt. Sa [documentation](docs/novacord-legacy.md) décrit uniquement cet ancien client WebView2, pas Voxcord.
