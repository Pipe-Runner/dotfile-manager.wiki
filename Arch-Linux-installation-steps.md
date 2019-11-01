# Pre-installation 

After booting from the live USB, we will be presented with a virtual zsh console as the **root** user.

## Step 1 - Set keyboard layout (optional)
To list the keyboard layout (Won't need this as US layout works fine):  
`ls /usr/share/kbd/keymaps/**/*.map.gz`

To change keyboard layout:  
`loadkeys <just-the-filename-not-path>`


## Step 2 - verify boot mode
UEFI ( Unified Extended Firmware Interface ) is a modern replacement for BIOS. UEFI cannot be installed and will come pre-installed with the mobo (no changes can be made). UEFI provides BIOS emulation so that old OS that expects a BIOS can also boot.

If UEFI mode is enabled on the mobo, then **Archiso **will boot Arch Linux accordingly via **systemd-boot**.

`ls /sys/firmware/efi/efivars`

If this **directory does not** exist then the **system may be booted in BIOS or CSM enabled mode**.
 
## Step 3 - connect to the internet
Check available network interfaces using the following command:  
`ip link`  
LAN interface will be prefixed with 
Preferably use **DHCP **for Dynamic IP.  
Using LAN will not require configuration to establish connection. To check, just ping any url.

## Step 4 - update system clock
`timedatectl set-ntp true`  
This will make sure system clock is in sync.

To check status use:  
`timedatectl status`

## Step 5 - partition the disks
The system will recognize storage devices and assign them as **block device**. These devices can read and write via buffered access.  
Block devices names will start with **sda/sde** if they are being handled by **kernel's SCSI driver subsystem**. Else they will have **nvme** in their name if they are attached to the NVM Express slot.  

To list the devices use:  
`fdisk -l`
  
The following partitions will be required:
### BIOS with MBR
* /mnt (mount point) == /dev/sdx1 (partition) == Linux (/) (partition type)
* [SWAP] == /dev/sdx2 == Linux Swap == >512MB
### UEFI with GPT
* /mnt/boot or /mnt/efi == /dev/sdx1 == EFI system partion == 260-512MB
* /mnt == /dev/sdx2 == Linux (/) 
* [SWAP] == /dev/sdx2 == Linux Swap == >512MB