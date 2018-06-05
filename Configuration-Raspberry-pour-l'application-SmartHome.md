La suite de cet article repose sur une installation d'une distribution Raspbian.

**Cet article n'est plus utile car une distribution Raspbian pré-configurée est en téléchargement sur la [page suivante](https://github.com/gelleouet/smarthome-raspberry/wiki/Bienvenue-sur-le-Wiki-SmartHome)**



# Configuration Linux

#### Chargement des modules au démarrage  
Fichier `/etc/modules`   
>     snd-bcm2835
>     w1-therm   
>     w1-gpio
>     i2c-bcm2708
>     i2c-dev

#### Configuration device tree (Linux Kernel >= 3.18)  
Fichier `/boot/config.txt`   
>     dtoverlay=w1-gpio,gpiopin=4
>     dtparam=i2c1=on
>     dtparam=i2c_arm=on

#### Désactivation de la console série  
Fichier `/boot/cmdline.txt`   
>     dwc_otg.lpm_enable=0 console=tty1 root=/dev/mmcblk0p6 rootfstype=ext4 elevator=deadline rootwait  

Fichier `/etc/inittab` : commenter les lignes
>     ####T0:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100  
>     ##T0:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100  

#### Configuration OpenZWave
Fichier `/etc/environnement`
>     LD_LIBRARY_PATH=/usr/local/lib

#### Configuration ports USB
Fichier `/etc/udev/rules.d/98-usb-serial.rules`
>     # Stick USB ZWave sur port ttyUSB10
>     SUBSYSTEM=="tty", ATTRS{idVendor}=="0658", ATTRS{idProduct}=="0200", SYMLINK+="ttyUSB10"
>     # Arduino sur port ttyUSB11
>     SUBSYSTEM=="tty", ATTRS{idVendor}=="2341", SYMLINK+="ttyUSB11"
>     # RFXCOM sur port ttyUSB12
>     SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", SYMLINK+="ttyUSB12"

#### Installation programmes divers
>     apt-get update
>     apt-get install i2c-tools
>     apt-get install git
>     apt-get install htop
>     dpkg-reconfigure locales
>     dpkg-reconfigure keyboard-configuration
>     dpkg-reconfigure tzdata

# Installation SmartHome-Raspberry

#### Clone dépôt github
>     cd ~
>     git clone https://github.com/gelleouet/smarthome-raspberry.git smarthome  
>     cd smarthome
>     chmod +x install.sh
>     ./install.sh
>     sudo reboot


[Retourner à l'application SmartHome](https://www.jdevops.com/smarthome)