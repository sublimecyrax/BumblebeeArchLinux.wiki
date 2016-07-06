##Complete installation manual with description
###Installing Bumblebee with Intel/NVIDIA for laptops on Arch Linux
For more info check [Bumblebee-ArchWiki](https://wiki.archlinux.org/index.php/Bumblebee)

Prepare for installing (if you have not done it) :
>***Installing Intel driver video:***

`sudo pacman -S mesa xf86-video-intel xf86-input-mouse xf86-input-synaptics xf86-input-keyboard`
###Now work
>***Installing Nvidia driver:***

`sudo pacman -S nvidia nvidia-utils bbswitch primus mesa-demos mesa-libgl && sudo reboot`

>***Installing Bumblebee:***

`sudo pacman -S bumblebee` and add a user to a group Bumblebee: `sudo gpasswd -a USER bumblebee`

>***Also enable bumblebeed.service and reboot your system:***

`sudo systemctl enable bumblebeed.service && sudo reboot`
>***Latest actions:***

`sudo mkinitcpio -p linux && sudo grub-mkconfig -o /boot/grub/grub.cfg`

### Useful commands
Optirun status:

`optirun --status`

Сheck FPS and look at the difference between optirun and primusrun :

`optirun glxspheres64`
`vblank_mode=0 primusrun glxspheres64`

