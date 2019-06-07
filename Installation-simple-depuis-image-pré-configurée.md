Ce type d'installation simplifiée permet de démarrer rapidement un nouveau Raspberry en copiant simplement une image Raspbian pré-configurée. Il n'y a pas besoin de se connecter sur le Raspberry pour installer les modules ou paquets : tout est déjà fait. Par contre, pour ceux qui veulent patcher système fonctionnel, il faut passer par la [procédure manuelle](https://github.com/gelleouet/smarthome-raspberry/wiki/Installation-compl%C3%A8te-depuis-image-vierge).
**Cette image est basée sur une Raspbian Lite, donc sans environnement graphique**

Images Raspbian pré-configurées disponibles en téléchargement :
* [2018-02-06-raspbian-jessie-smarthome](https://bemyhomesmart.s3.eu-west-3.amazonaws.com/iso/2016-05-27-raspbian-jessie-smarthome.zip). !! Ne fonctionne pas sur le Raspberry 3 B+ => utiliser la version stretch 
* [2018-04-18-raspbian-stretch-smarthome](https://bemyhomesmart.s3.eu-west-3.amazonaws.com/iso/2018-04-18-raspbian-stretch-smarthome.zip)

Suivre la procédure suivante pour l'installer sur une carte SD : [Raspbian SD Install]( http://raspbian-france.fr/creez-carte-sd-raspbian-raspberry-pi-windows/)

La distribution est préconfigurée avec :
* Clavier et langue en français
* Timezone Europe/Paris
* Modules 1-Wire et I2C
* Ports USB préconfigurés :
  * Arduino Mega (ttyUSB11)
  * ZWave.me (ttyUSB10)
  * Téléinfo TIC (ttyUSB0)
  * RFXCom 433Mhz (ttyUSB12)
* OpenZWave
* Serveur SSH
* Application BeMyHomeSmart développée en Node.JS et exécutée à chaque démarrage du Raspberry
* Monit pour détecter les arrêts de l'application Smarthome et le redémarrer automatiquement

Pour finaliser l'installation, il faut renseigner les informations de connexion à l'application Web. Pour cela, il suffit d'ouvrir le fichier "/boot/smarthome" situé à la racine de la carte SD. Cette partition est lisible depuis n'importe quel OS (Windows, Linux, etc). Vous pouvez donc éditer le fichier avant d'insérer la carte SD dans le Raspberry

Renseigner votre adresse mail (à la place de "insert_here_username"), le "applicationId" (à la place de "insert_here_application_id") que vous trouvez sur votre page [profil smarthome](https://www.jdevops.com/smarthome/profil/profil) et optionnellement le modèle du Raspberry (ne supprimez surtout pas les "). Insérez votre carte SD dans le Raspberry et démarrez le !

Ensuite, il faudra activer le Raspberry depuis l'application Web. Ceci permet de bloquer toute tentative de connexion frauduleuse. Aller sur la page [Agents](https://www.jdevops.com/smarthome/agent/agents) et cliquer sur le bouton "Activer" du nouvel agent.