# Premier tour d'horizon de GLF-OS

Après vous êtres connecté à votre session, vous remarquerez que GNOME est pré-configuré, et que vos pilotes graphiques sont déjà installés, que vous ayez une carte intel, amd ou nvidia, vous profitez d'ores et déjà, de pilotes frais prêts pour du gaming et du multimédia.

Nous vous proposons des extensions comme `GSConnect` pour vous connecter à votre smartphone, `Caféine` pour désactiver le `screensaver` et la suspension automatique (pratique pour éviter la mise en veille durant vos sessions gamings). 

L'extension `Dash-to-Dock` est également de la partie, les principaux launcher de jeux sont déjà épinglés !
D'autres extensions sont disponibles dans l'application _extensions_ non actives par défaut (comme `Bing Wallpaper`, `blur my shell`, `Tilling shell`, et d'autres).

Côté applications, nous vous proposons les applications de base pour répondre aux usages liés à la bureautique !

Les imprimantes sont pris en charge, vous n'avez qu'à l'ajouter à GNOME ! 

> [!NOTE]
> Les principaux pilotes sont présents pour répondre à un large panel de matériel. 
> Si votre imprimante n'est pas pris en charge, faites-le nous savoir en ouvrant une issue sur github ou via discord. 

`Easy Flatpak` est le magasin d'applications de GLF OS qui vous permettra d'ajouter à votre système des milliers d'applications! 

## Les commandes de base 

Pour faciliter les quelques interactions que vous pourriez avoir avec le terminal, nous avons ajoutés des commandes `glf`. 

> [!IMPORTANT]
> Ces nouvelles commandes sont des alias vers des commandes NixOS plus verbeuse.
> Notez que ces alias fonctionnent uniquement si vous avez la fonctionnalité expérimental `flake` d'activé, ce qui est le cas par défaut avec GLF-OS.

| Nom             | Fonction                                                         | Alias de                                                                                                          |
|------------------|------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `glf-update`    | Forcer la mise à jour de son système. Nécessite un redémarrage. | `sudo nix flake update --flake /etc/nixos`                                                                          
| `glf-systeminfo`| Voir les informations du système. | `echo -e "\n--- Infos ---";  inxi -M; echo -e "\n--- CPU ---"; lscpu \| grep -E "(Architecture\|CPU op-mode\|Vendor ID\|Model name\|Mode(s) opératoire(s) des processeurs\|Identifiant constructeur\|Nom de modèle)" \| awk "{print $@}"; echo -e "\n--- GPU ---"; lspci \| grep -E "VGA\|3D" \| xargs; echo -e "\n--- Disque ---"; df -h; echo -e "\n--- RAM ---"; free -h`|
| `GLFfetch` | Obtenir le Fetch spécifique à GLF-OS | 