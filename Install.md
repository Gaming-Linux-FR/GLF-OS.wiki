>[!WARNING]
> This page is under construction and may be incomplete.

# <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/requirement.svg" width="24"> Prerequisites

- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/usbKey.svg" width="32"> A USB flash drive with a minimum capacity of 8GB.
- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/balenaEtcher.png" width="32"> [Balena Etcher](https://etcher.balena.io/#download-etcher)

> [!CAUTION]
> We recommend using balena etcher instead of ventoy when flashing the ISO.
> Using ventoy sometimes seems to block the installation ISO at “step 1” of the boot process, but this is not systematic or specific to GLF-OS

- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/logo.png" width="32"> A GLF ISO image, downloadable from [torrent](https://github.com/GLF-OS/Nixos-by-GLF/releases/download/release/glf-os.torrent) or [directly](https://kdrive.infomaniak.com/app/share/280110/669a1cd6-21fd-4c5c-9ba0-c2f13b7bb18e).

> [!IMPORTANT]
> The host of the link to the ISO has a limit of **100 downloads per hour**.

- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/computer.svg" width="32"> A computer that meets the [minimum requirements](https://github.com/Gaming-Linux-FR/GLF-OS/wiki/minimalConfiguration).
- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/network.svg" width="32"> An internet connection.
	
## <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/checksum.svg" width="32"> Checksum Verification (Optional but recommended)

1. Téléchargez le fichier de checksum depuis l'un des liens de téléchargement.
2. Utilisez un outil de vérification de checksum pour comparer le fichier téléchargé avec le checksum fourni.

## <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/usbKey.svg" width="32"> Rendre l'USB bootable

1. **Branchez votre USB** : Insérez la clé USB dans votre ordinateur.
2. **Ouvrez Balena Etcher** : Lancez l'application Balena Etcher.
3. **Sélectionnez l'ISO** : Cliquez sur **Flash from file**, puis sélectionnez l'ISO GLF-OS.
4. **Sélectionnez la clé USB** : Cliquez sur **Select target**, puis choisissez votre clé USB.
5. **Flashez l'ISO** : Cliquez sur **Flash!** et attendez la fin de l'opération.

À présent, vous êtes prêt à installer GLF-OS. 🎉

## <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/installation.svg" width="32"> Installation

> [!IMPORTANT]
> - GLF-OS ne prend pas en charge `secureboot` pour le moment, vous devrez le désactiver avant l'installation auquel cas, vous aurez des difficultés à démarrer l'iso d'installation.
> - Les systèmes BIOS (legacy) et UEFI sont pris en charge.

### <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/boot.svg" width="24"> Démarrage depuis l'USB

1. **Redémarrez votre ordinateur** : Éteignez puis rallumez votre ordinateur.
2. **Accédez au menu de démarrage** : Appuyez sur la touche correspondante à votre constructeur pour accéder au menu de démarrage (voir [tableau des touches](https://www.malekal.com/liste-touches-acces-bios-boot-menu-constructeur/)).
3. **Sélectionnez votre clé USB** : Choisissez votre clé USB comme périphérique de démarrage.
   
### <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/settings.svg" width="24"> Configuration initiale

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/00.png">

1. **Menu de démarrage** : Un menu apparaît. Restez sur la première option. Si vous avez plus de 16Go de RAM, vous pouvez charger l'ISO dans la mémoire RAM avec l'option **copytoram**.
2. **Connexion Internet** : Si vous utilisez le Wi-Fi, connectez-vous en cliquant en haut à droite de l'écran, puis sélectionnez "Wi-Fi" et connectez-vous à votre réseau.

### <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/assistant.svg" width="24"> Assistant d'installation

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/01.png">
> <b>Langue</b> : Sélectionnez votre langue.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/02.png">
> <b>TimeZone</b>: Sélectionnez votre emplacement pour définir le fuseau horaire.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/03.png">
> <b>Clavier</b> : Sélectionnez la disposition de votre clavier.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/04.png">
> <b>Informations utilisateur</b> : Remplissez les informations relatives à votre utilisateur.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/05.png">
> <b>Environnement de bureau</b> : Sélectionnez l'environnement de bureau GNOME.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/06.png">
> <b>Partitionnement</b> : Cliquez sur "Effacer le disque".

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/07.png">
> <b>Lancement de l'installation</b> : Cliquez sur "Installer".

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/08.png">
> La barre de chargement restera *bloqué* un moment à 46%, c'est normal. Cliquez sur la loupe en bas à droite pour voir les détails de l'installation.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/09.png">

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/10.png">

### <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/end.svg" width="32"> Finalisation

1. **Redémarrage** : À la fin de l'installation, redémarrez votre ordinateur.
2. **Retirez la clé USB** : Après l'apparition d'un écran noir, retirez la clé USB.

Félicitations, vous avez installé GLF-OS avec succès ! 🎉
