# Utilities 
We need to start by downloading some basic utility programs.  
`sudo pacman -S git` 

# Set up an AUR helper 
We will use **yay**  
`git clone https://aur.archlinux.org/yay.git`  
`cd yay`  
`makepkg -si`  
  
To install a package using yay use:  
`yay -S <package_name>`  
  
**Note:** Yay uses similar syntax as that of pacman.