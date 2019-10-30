After booting from the live USB, we will be presented with a virtual zsh console as the **root** user.

## Step 1 - Set keyboard layout (optional)
To list the keyboard layout (Won't need this as US layout works fine):  
`ls /usr/share/kbd/keymaps/**/*.map.gz`

To change keyboard layout:  
`loadkeys <just-the-filename-not-path>`


## Step 2 - verify boot mode
UEFI ( Unified Extended Firmware Interface ) is a modern replacement for BIOS. UEFI cannot be installed and will come pre-installed with the mobo (no changes can be made). UEFI provides BIOS emulation so that old OS that expects a BIOS can also boot.

 