>[!WARNING]
> Cette page est en travaux et peut être incomplète.

# 📋 Pré-requis

- <img width="28" alt="usbKey" src="https://github.com/user-attachments/assets/deffde6b-f23c-4c0b-b94f-78379e2612ca" /> Une clé USB d'une capacité minimale de 8 Go.
- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/balenaEtcher.png" width="32"> [balenaEtcher](https://etcher.balena.io/#download-etcher)

> [!CAUTION]
> Nous vous recommandons l'utilisation de balenaEtcher à la place de Ventoy lors du flash de l'iso.
> L'utilisation de Ventoy semble parfois bloquer l'iso d'installation à "l'étape 1" du boot, ce n'est pas systématique ni spécifique à GLF-OS.

- <img src="https://github.com/Gaming-Linux-FR/GLF-OS/blob/omnislash/docs/assets/images/logo.png" width="24"> Une image ISO GLF OS, téléchargeable depuis [notre site web](https://www.gaminglinux.fr/glf-os/#brxe-rwextw).

- 🖥️ Un ordinateur répondant à la [configuration minimale](https://github.com/Gaming-Linux-FR/GLF-OS/wiki/Configuration-mat%C3%A9rielle-minimale).
- 🌐 Une connexion internet.
	
## 🫆 Vérification du Checksum (Optionnel mais recommandé)

1. Téléchargez le fichier de checksum depuis l'un des liens de téléchargement.
2. Utilisez un outil de vérification de checksum pour comparer le fichier téléchargé avec le checksum fourni.

## <img width="32" alt="usbKey" src="https://github.com/user-attachments/assets/deffde6b-f23c-4c0b-b94f-78379e2612ca" /> Rendre l'USB bootable

> [!IMPORTANT]
> Nous proposons ci-dessous un résumé des étapes. Si vous souhaitez plus de détails à ce sujet, vous pouvez consulter [ce tuto](https://codeberg.org/Gaming-Linux-FR/usb-bootable).

1. **Branchez votre USB** : Insérez la clé USB dans votre ordinateur.
2. **Ouvrez balenaEtcher** : Lancez l'application Balena Etcher.
3. **Sélectionnez l'ISO** : Cliquez sur **Flash from file**, puis sélectionnez l'ISO GLF-OS.
4. **Sélectionnez la clé USB** : Cliquez sur **Select target**, puis choisissez votre clé USB.
5. **Flashez l'ISO** : Cliquez sur **Flash!** et attendez la fin de l'opération.

À présent, vous êtes prêt à [installer](https://github.com/Gaming-Linux-FR/GLF-OS/wiki/Installation) GLF-OS. 🎉