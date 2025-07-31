Cette page est en travaux et peut être incomplète.

 Pré-requis
 Une clé USB d’une capacité minimale de 8Go.
 [Balena Etcher](https://etcher.balena.io/#download-etcher)

Nous vous recommandons l’utilisation de balena etcher à la place de ventoy lors du flash de l’iso. L’utilisation de ventoy semble parfois bloquer l’iso d’installation à “l’étape 1” du boot, ce n’est pas systématique ni spécifique à GLF-OS.

 Une image ISO GLF, téléchargeable via [torrent](https://github.com/GLF-OS/Nixos-by-GLF/releases/download/release/glf-os.torrent) ou [directement](https://kdrive.infomaniak.com/app/share/280110/669a1cd6-21fd-4c5c-9ba0-c2f13b7bb18e).

L’hébergeur du lien vers l’iso a une limite de 100 téléchargements par heure.

 Un ordinateur répondant à la [configuration minimale](https://gaming-linux-fr.github.io/GLF-OS/pages/documentation/minimalConfiguration.html).
 Une connexion internet.
 Vérification du Checksum (Optionnel mais recommandé)
Téléchargez le fichier de checksum depuis l’un des liens de téléchargement.
Utilisez un outil de vérification de checksum pour comparer le fichier téléchargé avec le checksum fourni.
 Rendre l’USB bootable
Branchez votre USB : Insérez la clé USB dans votre ordinateur.
Ouvrez Balena Etcher : Lancez l’application Balena Etcher.
Sélectionnez l’ISO : Cliquez sur Flash from file, puis sélectionnez l’ISO GLF-OS.
Sélectionnez la clé USB : Cliquez sur Select target, puis choisissez votre clé USB.
Flashez l’ISO : Cliquez sur Flash! et attendez la fin de l’opération.
À présent, vous êtes prêt à installer GLF-OS. 🎉

 Installation
GLF-OS ne prend pas en charge secureboot pour le moment, vous devrez le désactiver avant l’installation auquel cas, vous aurez des difficultés à démarrer l’iso d’installation.
Les systèmes BIOS (legacy) et UEFI sont pris en charge.
 Démarrage depuis l’USB
Redémarrez votre ordinateur : Éteignez puis rallumez votre ordinateur.
Accédez au menu de démarrage : Appuyez sur la touche correspondante à votre constructeur pour accéder au menu de démarrage (voir [tableau des touches](https://www.malekal.com/liste-touches-acces-bios-boot-menu-constructeur/)).
Sélectionnez votre clé USB : Choisissez votre clé USB comme périphérique de démarrage.
 Configuration initiale


Menu de démarrage : Un menu apparaît. Restez sur la première option. Si vous avez plus de 16Go de RAM, vous pouvez charger l’ISO dans la mémoire RAM avec l’option copytoram.
Connexion Internet : Si vous utilisez le Wi-Fi, connectez-vous en cliquant en haut à droite de l’écran, puis sélectionnez “Wi-Fi” et connectez-vous à votre réseau.
 Assistant d’installation
 Langue : Sélectionnez votre langue.

 TimeZone: Sélectionnez votre emplacement pour définir le fuseau horaire.

 Clavier : Sélectionnez la disposition de votre clavier.

 Informations utilisateur : Remplissez les informations relatives à votre utilisateur.

 Environnement de bureau : Sélectionnez l’environnement de bureau GNOME.

 Partitionnement : Cliquez sur “Effacer le disque”.

 Lancement de l’installation : Cliquez sur “Installer”.



La barre de chargement restera bloqué un moment à 46%, c’est normal. Cliquez sur la loupe en bas à droite pour voir les détails de l’installation.




 Finalisation
Redémarrage : À la fin de l’installation, redémarrez votre ordinateur.
Retirez la clé USB : Après l’apparition d’un écran noir, retirez la clé USB.
Félicitations, vous avez installé GLF-OS avec succès ! 🎉