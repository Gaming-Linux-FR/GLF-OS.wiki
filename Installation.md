>[!WARNING]
> Cette page est en travaux et peut être incomplète.

# <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/requirement.svg" width="24"> Pré-requis

- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/usbKey.svg" width="32"> Une clé USB d'une capacité minimale de 8 Go.
- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/balenaEtcher.png" width="32"> [balenaEtcher](https://etcher.balena.io/#download-etcher)

> [!CAUTION]
> Nous vous recommandons l'utilisation de balenaEtcher à la place de Ventoy lors du flash de l'iso.
> L'utilisation de Ventoy semble parfois bloquer l'iso d'installation à "l'étape 1" du boot, ce n'est pas systématique ni spécifique à GLF-OS.

- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/logo.png" width="32"> Une image ISO GLF OS, téléchargeable depuis [notre site web](https://www.gaminglinux.fr/glf-os/#brxe-rwextw).

- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/computer.svg" width="32"> Un ordinateur répondant à la [configuration minimale](https://github.com/Gaming-Linux-FR/GLF-OS/wiki/Configuration-mat%C3%A9rielle-minimale).
- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/network.svg" width="32"> Une connexion internet.
	
## <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/checksum.svg" width="32"> Vérification du Checksum (Optionnel mais recommandé)

1. Téléchargez le fichier de checksum depuis l'un des liens de téléchargement.
2. Utilisez un outil de vérification de checksum pour comparer le fichier téléchargé avec le checksum fourni.

## <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/usbKey.svg" width="32"> Rendre l'USB bootable

> [!IMPORTANT]
> Nous proposons ci-dessous un résumé des étapes. Si vous souhaitez plus de détails à ce sujet, vous pouvez consulter [ce tuto](https://codeberg.org/Gaming-Linux-FR/usb-bootable).

1. **Branchez votre USB** : Insérez la clé USB dans votre ordinateur.
2. **Ouvrez balenaEtcher** : Lancez l'application Balena Etcher.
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
