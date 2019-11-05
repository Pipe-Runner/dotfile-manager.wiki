With a basic installation ready, we can now finally start to install xserver and a functional UI.

# XServer and Xinit installation
`sudo pacman -S xorg`  
  
To start window managers / desktop environments manually without a display manager, one can make use of **startx** command. To make use of it, install the following package:  
  
`sudo pacman -S xorg-xinit`  
  
Users can optionally make changes to the **~/.xinitrc** file to start WMs/DEs by default with the startx command.

