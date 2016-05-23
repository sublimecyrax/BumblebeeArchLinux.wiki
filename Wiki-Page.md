# Installing Bumblebee with Intel/NVIDIA for laptops Arch Linux.
**If you use notebook with 2 video card (Intel and Nvidia) this is description for you.**

 Prepare for installing (if you have not done it) :

`sudo pacman -S mesa xf86-video-intel xf86-input-mouse xf86-input-synaptics xf86-input-keyboard`

1. Installing Bumblebee with Intel/NVIDIA:

`sudo pacman -S bumblebee`

And add a user to a group Bumblebee:

`sudo gpasswd -a USER bumblebee`

2. Installing Nvidia driver,bbswitch,primus and mesa-demos:

`sudo pacman -S nvidia nvidia-utils bbswitch primus mesa-demos`


3. Also enable bumblebeed.service and reboot your system:

`sudo systemctl enable bumblebeed.service && sudo reboot`

4. Latest actions:

`sudo mkinitcpio -p linux && sudo grub-mkconfig -o /boot/grub/grub.cfg`


## Useful commands
Optirun status: `optirun --status`

Сheck FPS and look at the difference between optirun and primusrun : `optirun glxspheres64` and `vblank_mode=0 primusrun glxspheres64`


 