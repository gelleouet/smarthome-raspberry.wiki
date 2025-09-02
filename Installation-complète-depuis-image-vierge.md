Ce type d'installation complète permet de configurer soi-même un Raspberry en contrôlant finement les modules/paquets installés. Il permet aussi de configurer un Raspberry avec ou sans environnement graphique, ce qui n'est pas le cas avec la méthode simple car l'image est basée sur une Raspbian Liste (sans environnement graphique). Cela peut être utile si le Raspberry est placé dans le salon et qu'il est aussi utilisé en tant que media center par exemple.

### Téléchargement / Installation de l'image Raspbian

Télécharger la version désirée depuis le site [Raspbian] (https://www.raspberrypi.org/downloads/raspbian/).  
Suivre la procédure suivante pour l'installer sur une carte SD : [Raspbian SD Install]( http://raspbian-france.fr/creez-carte-sd-raspbian-raspberry-pi-windows/)  
Autoriser la connexion en SSH en créant un fichier "ssh" à la racine de la partition Boot [voir documentation officielle](https://www.raspberrypi.org/documentation/remote-access/ssh/) avant d'insérer la carte SD dans le Raspberry

### Connexion
Connexion en SSH sur le port 22 (pour windows via putty par exemple)
* login par défaut : pi
* password : raspberry  

**!! Attention** : si vous vous connectez en SSH, pas de soucis de clavier, mais sinon le Raspberry est par défaut en mode qwerty. Donc pour la saisie du password, inversez le a et le q

### Mise à jour et installation des paquets

Passer en mode root (super administrateur)
> sudo su

Changer langue, pays (locale), fuseau horaire depuis l'outil de configuration de Raspbian
> raspi-config  

Utiliser les différents menus pour ajuster la configuration :
* Localisation Options > Change Locale  : activer les 3 fr_FR, puis sélectionner "fr_FR.utf-8" pour la locale par défaut
* Localisation Options > Change Timezone : sélectionner "europe" puis "paris"
* Localisation Options > Change keyboard : sélectionner "generic 105-key", puis "other", puis "french", puis encore "french", puis "the default for the layout", puis "no compose key"
* Interfacing options > P2 SSH > sélectionnez "oui" (Si SSH n'a pas été activé avant le boot)

Quitter le menu avec "Finish"

Mettre à jour les dépôts
> apt-get update

Mettre à jour les paquets
> apt-get upgrade  

Gestionnaire du dépôt git
> apt-get install git

Commandes pour gérer le bus I2C (ex : module température, humidité, etc.)
> apt-get install i2c-tools

Exécutable NodeJS
> apt-get install nodejs

Gestionnaire dépendance NodeJS
> apt-get install npm

Librairies compilation
> apt-get install libudev-dev  
> apt-get install build-essential  
> apt-get install libssl-dev  

Service supervision programme ou ressource (permet de surveiller le programme smarthome afin de le redémarrer en cas de plantage)
> apt-get install monit  

Montage image virtuelle pour créer une image Raspbian personnalisée  
Pour utiliser cette commande et créer des images, [suivre la procédure](https://github.com/b-s101/build-raspberrypi-image/blob/master/cross-mod/mod.sh)  
> apt-get install kpartx  

### Installation des modules NodeJS

> cd /opt  

Gestionnaire interruption pour détecter le changement d'état des ports GPIO
> npm install epoll  
> npm install onoff  

Bus de données
> npm install i2c-bus  
> npm install pi-gpio   

Implémentation webservice client
> npm install ws  
> npm install node-uuid  

Requête simple HTTP/HTTPS avec les certificats
> npm install request  
> npm install ssl-root-cas  

Gestionnaire lecture/écriture port série (problème de rétrocompatibilité nodeJS v8)
> npm install serialport@6.2.0  

Utilitaires
> npm install node-gyp

Permet d'accéder à un terminal depuis l'application web en passant par un websocket à distance
> npm install pty

Base de données JavaScript : gestionnaire offline
> npm install lokijs

Tests unitaires
> npm install mocha  
> npm install chai  

Module Open-ZWave. A n'installer que si vous avez installé la librairie Open-ZWave
> npm install openzwave-shared@1.7.2


Maintenir la compatibilité avec ancienne version de NodeJS (changement nom exécutable)
> ln -s /usr/bin/nodejs /usr/sbin/node

### Librairie OpenZwave 

**Optionnel **: si vous n'utilisez pas ce protocole, pas besoin de lancer l'installation car le temps de compilation est assez long. Et puis, vous pourrez toujours le faire le jour où vous rajoutez une  extension USB.
> cd /opt  
> git clone https://github.com/OpenZWave/open-zwave.git  
> cd open-zwave  
> PREFIX=/usr/local make  
> make install  
> cd /opt  
> npm install openzwave-shared@1.7.2

Editer le fichier /etc/environment et rajouter la ligne
> LD_LIBRARY_PATH=/usr/local/lib

Si erreur au démarrage de type "libopenzwave.so : cannot open shared object file: No such file or directory", lancer la commande
> sudo ldconfig


### Installation programme BeMyHomeSmart

> cd  /opt  
> mkdir smarthome  
> cd /opt/smarthome  
> git clone https://github.com/gelleouet/smarthome-raspberry.git .

Branchement sur la branche "stretch" (compatible distribution stretch)
> git checkout stretch

Création du service smarthome pour Raspbian
> cp smarthome /etc/init.d/  
> chmod +x /etc/init.d/smarthome  

Ajout des configuration pour les logs et monit (superviseur service/ressource)
> cp conf/monit/smarthome /etc/monit/conf.d/  
> cp conf/logrotate/smarthome /etc/logrotate.d/  

Changement de la configuration de monit  
Editer le fichier ``/etc/monit/monitrc  
Décommenter les lignes 155 à 157 :  
>    set httpd port 2812 and  
>    use address localhost  
>    allow localhost  
  
Recharger la config
> service monit reload

**!! La suite de la procédure nécessite d'avoir créé un compte sur l'application BeMyHomeSmart**. [Créer un compte](https://www.jdevops.com/smarthome/register/account)

Ajout des credentials (identifiants de connexion au serveur)
> chmod +x scripts/config.sh  
> scripts/config.sh  

Puis renseigner les éléments : 
   * username : adresse email utilisée pour la création du compte
   * applicationId : le récupérer depuis [votre profil](https://www.jdevops.com/smarthome/profil/profil), rubrique "Applications"
   * Raspberry model : vous pouvez ajuster le nom

Le fichier de config ainsi préparé est placé à l'endroit : /boot/smarthome   
Ce fichier sera ainsi accessible depuis n'importe quel système en insérant la carte SD

[Voir les options de configuration du fichier /boot/smarthome](https://github.com/gelleouet/smarthome-raspberry/wiki/Fichier-de-configuration)

### Configuration système

Chargement des modules au démarrage  
Editer le fichier "/etc/modules" et rajouter les lignes suivantes :
> snd-bcm2835   
> w1-therm    
> w1-gpio  
> i2c-bcm2708  
> i2c-dev  

Configuration device tree (Linux Kernel >= 3.18)  
Editer le fichier /boot/config.txt et rajouter les lignes suivantes à la fin du fichier :
> dtoverlay=w1-gpio,gpiopin=4  
> dtparam=i2c1=on  
> dtparam=i2c\_arm=on  

Configuration ports USB  
Créer le fichier /etc/udev/rules.d/98-usb-serial.rules avec le contenu suivant :
> \# Stick USB ZWave sur port ttyUSB10  
> SUBSYSTEM=="tty", ATTRS{idVendor}=="0658", ATTRS{idProduct}=="0200", SYMLINK+="ttyUSB10"  
> \# Arduino sur port ttyUSB11  
> SUBSYSTEM=="tty", ATTRS{idVendor}=="2341", SYMLINK+="ttyUSB11"  
> \# RFXCOM sur port ttyUSB12  
> SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", SYMLINK+="ttyUSB12"  

# Test démarrage et connexion serveur

> cd /opt/smarthome  
> nodejs smarthome.js

Le message suivant doit apparaître en boucle : "Websocket - Subscribe request failed !"

Le Raspberry s'est bien connecté à l'application mais celui-ci doit être activé manuellement.
Aller sur la page [agents](https://www.jdevops.com/smarthome/agent/agents) et cliquer sur le bouton "activer" du nouvel agent détecté. Après cela, le Raspberry devrait passer en mode "online"

"CTRL+C" pour quitter le programme.

et reboot pour activer smarthome au démarrage avec le gestionnaire monit
