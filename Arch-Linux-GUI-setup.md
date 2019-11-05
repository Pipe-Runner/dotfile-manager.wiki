With a basic installation ready, we can now finally start to install xserver and a functional UI.

# XServer and Xinit installation
`sudo pacman -S xorg`  
  
To start window managers / desktop environments manually without a display manager, one can make use of **startx** command. To make use of it, install the following package:  
  
`sudo pacman -S xorg-xinit`  
  
Users can optionally make changes to the **~/.xinitrc** file to start WMs/DEs by default with the startx command.

# Set up an AUR helper
We need to start by downloading some basic utility programs.  
`sudo pacman -S git`  

We will use **yay**  
`git clone https://aur.archlinux.org/yay.git`  
`cd yay`  
`makepkg -si`  
  
To install a package using yay use:  
`yay -S <package_name>`  
  
**Note:** Yay uses similar syntax as that of pacman.