# Troubleshooting form for GLF-OS users

This form is designed to help users provide clear and relevant information to those assisting them so that they can focus on resolving the issue.
We do not request any sensitive or personal information. 


## 1. Problem description:

* **Problem description:** What problem are you experiencing?
* **Date the problem occurred:** When did the problem start, when did you notice it?
* **Current activity:** What were you doing when the problem occurred? 

## 2. System information: 

- **Open the Console application:**
- **Copy and paste the following command into the application:**

```bash
nix-shell -p pciutils util-linux inxi gawk --run '
echo -e "\n--- Infos ---" 
inxi -M 
echo -e "\n--- CPU ---" 
lscpu | grep -E "(Architecture|CPU op-mode|Vendor ID|Model name|Mode\(s\) opératoire\(s\) des processeurs|Identifiant constructeur|Nom de modèle)" | awk "{print \$0}" 
echo -e "\n--- GPU ---" 
lspci | grep -E "VGA|3D" 
echo -e "\n--- Disque ---" 
df -h 
echo -e "\n--- RAM ---" 
free -h
'
```

> [!NOTE]
> An alias that offers the same command: `glf-systemInfo`

## 3. Actions already taken:

- Steps taken: Have you already tried solutions to resolve the issue? (**Yes**/**No**)
  - If yes, describe what you did.

## 4. Configuration changes:

- **Changes made:** Have you modified the default configuration? (**Yes**/**No**)
- **Details of changes:** If yes, describe the changes made.

## 5. Impact of the problem:

- 🪦 Blocking: I cannot use the system.

- 🚨 Major: Critical features are unavailable.

- ⚠️ Minor: Annoying, but manageable.

- 👁 Cosmetic: Visual or comfort issue only.

## 6. Additional information:

- **Other details:** Provide any other information you deem relevant.

## 7. Flocon version

- **Provide information about your Flocon version:**
- **Open the `Console` application:**
- **Provide the command output:**

```bash
cat /etc/nixos/flake.lock
```












