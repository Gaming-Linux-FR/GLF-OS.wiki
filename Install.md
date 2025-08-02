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

1. Download the checksum file from one of the download links.
2. Use a checksum verification tool to compare the downloaded file with the provided checksum.

## <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/usbKey.svg" width="32"> Make the USB bootable

1. **Plug in your USB drive**: Insert the USB drive into your computer.
2. **Open Balena Etcher**: Launch the Balena Etcher application.
3. **Select the ISO**: Click **Flash from file**, then select the GLF-OS ISO.
4. **Select the USB drive**: Click **Select target**, then choose your USB drive.
5. **Flash the ISO**: Click **Flash!** and wait for the operation to complete.

Now you are ready to install GLF-OS. 🎉

## <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/installation.svg" width="32"> Installation

> [!IMPORTANT]
> - GLF-OS does not currently support `secureboot`. You will need to disable it before installation, otherwise you will have difficulty booting the installation ISO.
> - BIOS (legacy) and UEFI systems are supported.

### <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/boot.svg" width="24"> Booting from USB

1. **Restart your computer**: Turn off your computer and then turn it back on.
2. **Access the startup menu**: Press the key corresponding to your manufacturer to access the startup menu (see [key table FR website](https://www.malekal.com/liste-touches-acces-bios-boot-menu-constructeur/)).
3. **Select your USB drive**: Choose your USB drive as the boot device.
   
### <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/settings.svg" width="24"> Initial setup

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/00.png">

1. **Startup menu**: A menu will appear. Stay on the first option. If you have more than 16GB of RAM, you can load the ISO into RAM using the **copytoram** option.
2. **Internet connection**: If you are using Wi-Fi, connect by clicking on the top right of the screen, then select “Wi-Fi” and connect to your network.

### <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/assistant.svg" width="24"> Installation wizard

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/01.png">
> <b>Language</b> : Select your language.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/02.png">
> <b>TimeZone</b>: Select your location to set the time zone.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/03.png">
> <b>Keyboard</b> : Select your keyboard layout.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/04.png">
> <b>User information</b> : Fill in your user information.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/05.png">
> <b>Desktop environment</b> : Select the GNOME desktop environment.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/06.png">
> <b>Partitioning</b> : Click on “Erase Disk.”

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/07.png">
<b>Start the installation</b>: Click “Install.”

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/08.png">
>The loading bar will remain *stuck* at 46% for a moment, which is normal. Click on the magnifying glass at the bottom right to see the installation details.

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/09.png">

> <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/pages/documentation/installationAssets/10.png">

### <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/end.svg" width="32"> Finalisation

1. **Redémarrage** : À la fin de l'installation, redémarrez votre ordinateur.
2. **Retirez la clé USB** : Après l'apparition d'un écran noir, retirez la clé USB.

Félicitations, vous avez installé GLF-OS avec succès ! 🎉
