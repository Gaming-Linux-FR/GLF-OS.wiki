# First overview of GLF-OS

After logging in to your session, you will notice that GNOME is pre-configured and that your graphics drivers are already installed. Whether you have an Intel, AMD, or NVIDIA card, you can already enjoy fresh drivers ready for gaming and multimedia.

We offer extensions such as GSConnect to connect to your smartphone, Caffeine to disable the screensaver and automatic suspension (useful for avoiding standby during your gaming sessions). 

The Dash-to-Dock extension is also included, with the main game launchers already pinned!
Other extensions are available in the _extensions_ application, which are not enabled by default (such as `Bing Wallpaper`, `blur my shell`, `Tilling shell`, and others).

In terms of applications, we offer basic applications to meet your office needs!

Printers are supported, just add them to GNOME!

> [!NOTE]
> The main drivers are available to support a wide range of hardware. 
> If your printer is not supported, let us know by opening an issue on GitHub or via Discord. 

`Easy Flatpak` is the GLF OS app store that allows you to add thousands of apps to your system! 

## Basic commands 

To make it easier for you to interact with the terminal, we've added `glf` commands. 

> [!IMPORTANT]
> These new commands are aliases for more verbose NixOS commands.
> Note that these aliases only work if you have the experimental `flake` feature enabled, which is the case by default with GLF-OS.

| Name             | Function                                                         | Alias of                                                                                                          |
|------------------|------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `glf-update`    | Force your system to update. Requires a restart. | `sudo nix flake update --flake /etc/nixos`                                                                          
| `glf-systeminfo`| See system information. | `echo -e "\n--- Infos ---";  inxi -M; echo -e "\n--- CPU ---"; lscpu \| grep -E "(Architecture\|CPU op-mode\|Vendor ID\|Model name\|Mode(s) opératoire(s) des processeurs\|Identifiant constructeur\|Nom de modèle)" \| awk "{print $@}"; echo -e "\n--- GPU ---"; lspci \| grep -E "VGA\|3D" \| xargs; echo -e "\n--- Disque ---"; df -h; echo -e "\n--- RAM ---"; free -h`||
| `GLFfetch` | Obtain the GLF-Os specific Fetch | 