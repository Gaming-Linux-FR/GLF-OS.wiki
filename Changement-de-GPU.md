> [!WARNING]
> Page en cours de rédaction

Pendant l'installation de GLF OS les pilotes pour votre carte graphique (GPU) sont installés de manière transparente.
GLF OS étant un système déclaratif, le changement de GPU nécessite quelques ajustements dans certains cas :

### Passer de AMD -> AMD 
Vous n'avez rien à faire.

<br/>

### Passer de Nvidia -> AMD
Vous pouvez choisir de ne rien faire non plus, votre GPU AMD sera détecté et fonctionnel.
Cependant vous pouvez dans un soucis de faire le ménage, vouloir supprimer tout ce qui touche au pilote NVIDIA.
Dans ce cas précis il faudra modifier le fichier `/etc/nixos/configuration.nix` en supprimant ce bloc de lignes :

```nix
glf.nvidia_config = {
   enable = true;
   laptop = false;
   # NVIDIA Corporation GA104 [GeForce RTX 3070] (rev a1)
   nvidiaBusId = "PCI:41:0:0";
 };
```

> [!NOTE]
> Notez qu'il peut y avoir des différences suivant les modèles de GPU

<br/>

### Passer de AMD -> Nvidia 
Ici nous sommes dans la situation inverse de celle du dessus.
Il faut ajouter le  bloc  de ligne suivant  :  
```nix
glf.nvidia_config = {
   enable = true;
   laptop = false;
 };
```
dans le fichier `/etc/nixos/customConfig/default.nix`

> [!WARNING]
> Ne rajouter pas ce bloc de lignes dans le `/etc/nixos/configuration.nix` comme vu dans le paragraphe au dessus.
> Préférez le fichier `/etc/nixos/customConfig/default.nix` pour tout ajouts de votre part.