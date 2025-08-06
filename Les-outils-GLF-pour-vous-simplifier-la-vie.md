Vous trouverez sur cette page, tous les outils mis à disposition par GLF pour simplifier de nombreuses actions.

## Installer des applications grâce à Easy Flatpak

GLF OS possède la logithèque EasyFlatpak qui vous permet d'installer vos logiciels au format flatpak en quelques clics.

Il est également possible d'installer plusieurs applications en une seule fois.
Nous avons aussi créé des groupes d'application classés par thème : Gaming, Créations graphiques et Développement logiciel.

<img width="1360" height="768" alt="GLF-OS-Beta-Easy-Flatpak" src="https://github.com/user-attachments/assets/7ec2e234-b66f-4a07-8589-7b990964ba4a" />

## Gérer vos disques avec Nix Disk

GLF OS est fournit avec un outil de gestion de disques.
Vous pourrez monter vos disques secondaires via une interface graphique.
Vous les retrouverez ainsi automatiquement montés et accessibles à chaque redémarrage.

<img width="1360" height="768" alt="GLF-OS-Beta-Nix-Disk-Manager" src="https://github.com/user-attachments/assets/83dd331f-56e2-4391-96fa-ab4a96e65d0c" />

## Afficher des stats sur l'utilisation de votre matériel en jeu

Mangohud préinstallé et configurable grâce à notre outil maison "GLF-OS MongoHud Configuration" :

<img width="1360" height="768" alt="GLF-OS-Beta-MangoHud-Presets" src="https://github.com/user-attachments/assets/9d6fa615-91b1-4888-8358-8fa50910e525" />

## Outil pour changer de version / édition

Si GLF OS est principalement axée sur le Gaming, elle offre aussi des outils pour les créateurs de contenus avec son édition Studio !

Cette édition embarque les outils OBS, Kdenlive, GIMP, Audacity et surtout Davinci Resolve (version gratuite ou studio). Pour profiter de cette édition, vous pouvez faire ce choix directement à l'installation de GLF OS ou plus tard graĉe à l'outil "GLF-OS Environment Selection" qui permet de changer d'environnement de bureau et d'édition.

<img width="1360" height="768" alt="GLF-OS-Beta-outil-select-DE" src="https://github.com/user-attachments/assets/29b7c428-9953-4288-9980-c76dfac76dba" />


## Basculer de Stable à Testing (et vice et versa)

Blabla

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