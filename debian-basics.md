
# deb packages

`sudo apt-get install ssh git gnome-terminal autokey-gtk`

# chrome

1. add `/etc/apt/sources.list.d/google-chrome.list` 
  
   ```deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main```

2. `apt-get update ; apt-get install google-chrome google-chrome-stable`

# boot setup
ln -sf ~/boot/dotfiles/.gconf          ~/.gconf
ln -sf ~/boot/dotfiles/.bashrc         ~/.bashrc
ln -sf ~/boot/dotfiles/.config/xfce4   ~/.config/xfce4

# disable screen blanking / shutdown
xset -dpms
xset s off
xset s noblank