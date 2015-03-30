La suite de cet article repose sur une installation d'une distribution Raspbian.

# Configuration Linux

1 Chargement des modules au démarrage
Fichier /etc/modules
    w1-therm
    w1-gpio
2 Configuration device tree (Linux Kernel >= 3.18)
Fichier /boot/config.txt
    dtoverlay=w1-gpio,gpiopin=4
