> [!WARNING]
> Page en cours de rédaction

Pendant l'installation de GLF OS les pilotes pour votre carte graphique (GPU) sont installés de manière transparente.
GLF OS étant un système déclaratif, le changement de GPU nécessite quelques ajustements dans certains cas :

### Passer de AMD -> AMD 
Vous n'avez rien à faire.

### Passer de Nvidia -> AMD
Vous pouvez choisir de ne rien faire non plus, votre GPU AMD sera détecté et fonctionnel.
Cependant vous pouvez dans un soucis de faire le ménage, vouloir supprimer tout ce qui touche au pilote NVIDIA.
Dans ce cas précis il faudra modifier le fichier `/etc/nixos/configuration.nix` en supprimant ce bloc de lignes :

<img width="604" height="166" alt="SupprimerNvidia" src="https://github.com/user-attachments/assets/1ac64698-1f88-41e0-a2c7-b9e668cb7f2c" />


### Passer de AMD -> Nvidia 
Ici nous sommes dans la situation inverse de celle du dessus.
Il faut ajouter le  bloc  de ligne suivant  :  
<img width="604" height="166" alt="SupprimerNvidia" src="https://github.com/user-attachments/assets/1ac64698-1f88-41e0-a2c7-b9e668cb7f2c" />  <br/>
dans le fichier `/etc/nixos/customConfig/default.nix` ou bien dans `/etc/nixos/configuration.nix`