La suite de cet article repose sur une installation d'une distribution Raspbian.

# Configuration Linux

#### Chargement des modules au démarrage  
Fichier `/etc/modules`   
>     w1-therm   
>     w1-gpio

#### Configuration device tree (Linux Kernel >= 3.18)  
Fichier `/boot/config.txt`   
>     dtoverlay=w1-gpio,gpiopin=4

#### Désactivation de la console série  
Fichier `/boot/cmdline.txt`   
>     dwc_otg.lpm_enable=0 console=tty1 root=/dev/mmcblk0p6 rootfstype=ext4 elevator=deadline rootwait  

Fichier `/etc/inittab` : commenter les lignes
>     ####T0:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100  
>     ##T0:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100  

#### Configuration OpenZWave
fichier `/etc/environnement`
>     LD_LIBRARY_PATH=/usr/local/lib

# Installation SmartHome-Raspberry

#### Clone dépôt github
>     cd ~
>     git clone https://github.com/gelleouet/smarthome-raspberry.git smarthome  
>     cd smarthome
>     chmod +x install.sh
>     ./install.sh
>     sudo reboot


[Retourner à l'application SmartHome](https://www.jdevops.com/smarthome)