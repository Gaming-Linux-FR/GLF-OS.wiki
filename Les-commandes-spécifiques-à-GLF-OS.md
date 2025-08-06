Pour faciliter les quelques interactions que vous pourriez avoir avec le terminal, nous avons ajoutés des commandes `glf`. 

> [!IMPORTANT]
> Ces nouvelles commandes sont des alias vers des commandes NixOS plus verbeuse.
> Notez que ces alias fonctionnent uniquement si vous avez la fonctionnalité expérimental `flake` d'activé, ce qui est le cas par défaut avec GLF-OS.

| Nom             | Fonction                                                         | Alias de                                                                                                          |
|------------------|------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `glf-update`    | Forcer la mise à jour de son système. Nécessite un redémarrage. | `sudo nix flake update --flake /etc/nixos`                                                                          
| `glf-systeminfo`| Voir les informations du système. | `echo -e "\n--- Infos ---";  inxi -M; echo -e "\n--- CPU ---"; lscpu \| grep -E "(Architecture\|CPU op-mode\|Vendor ID\|Model name\|Mode(s) opératoire(s) des processeurs\|Identifiant constructeur\|Nom de modèle)" \| awk "{print $@}"; echo -e "\n--- GPU ---"; lspci \| grep -E "VGA\|3D" \| xargs; echo -e "\n--- Disque ---"; df -h; echo -e "\n--- RAM ---"; free -h`|
| `GLFfetch` | Obtenir le Fetch spécifique à GLF-OS | 