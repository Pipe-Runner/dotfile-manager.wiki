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
  
Now create a new file in the home directory with the name of **.xinitrc** with the following content:  
`exec i3`  
  
This will start i3 by default by using the `startx` command.


***


## Install utilities
This includes a dmenu alternative, a file explorer, a wallpaper and screenshot tool and a window compositor.
`sudo pacman -S rofi thunar feh screenfetch compton`  


***


# Fonts
## A GUI font-manager
Having a GUI based font manager will make changing and testing new fonts a hell lot easier. We will install one from Arch   
`yay -S font-manager`  
  
**Note:** While using font names, use whatever name the GUI tool shows.

## Install all necessary fonts from AUR
Most of the basic fonts get installed while installing VS Code, Browser and other such UI based applications, but specific fonts need to be downloaded via AUR. We will use Fira-Code Nerd Fonts for our code editor, i3wm and GTK applications.
  
`yay -S nerd-fonts-fira-code`
  
To use it, we have to look for **FuraCode Nerd Font**.
  
# Terminal emulator
`sudo pacman -S termite`

## Configuring the terminal emulator
Termite makes use of the **config** file placed in **~/.config/termite/**. Copy paste the config files present in this repo to get started. We are using the FuraCode Nerd Font for this too.

# Web browser
`sudo pacman -S brave-bin`

## Install lxappearance (GTK3+)
This tool will allow us to change the themes and icons being used by GTK2 and GTK3 bases apps on a system wide level.  
`sudo pacman -S community/lxappearance-gtk3`

Then download the theme and icon pack as needed from AUR. It will get listed in the menu. 
**Note:** I would recommend using Paper icons and Numix dark-blue theme.   
Also Qt based applications will automatically use GTK2 themes.

## Install audio utilities
`sudo pacman -S alsa-utils`  
This will let you use the alsamixer utility to control audio.
