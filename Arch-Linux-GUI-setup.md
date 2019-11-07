With a basic installation ready, we can now finally start to install xserver and a functional UI.

# XServer and Xinit installation
`sudo pacman -S xorg`  
  
To start window managers / desktop environments manually without a display manager, one can make use of **startx** command. To make use of it, install the following package:  
  
`sudo pacman -S xorg-xinit`  
  
Users can optionally make changes to the **~/.xinitrc** file to start WMs/DEs by default with the startx command.

# i3WM
Start by installing the i3 group:  
`sudo pacman -S i3`  
**Note:** i3-gaps will be installed by default.

## Install utilities
`sudo pacman -S rofi thunar aria2 wget feh screenfetch compton`  
  
## Install a terminal emulator
`sudo pacman -S rxvt-unicode`

## Install a Web browser
`sudo pacman -S brave-bin`

## Install all necessary fonts

## Install audio utilities

