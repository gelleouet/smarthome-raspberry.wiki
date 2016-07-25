[Retourner à l'application SmartHome](https://www.jdevops.com/smarthome)

# Sommaire

## [1. Installation sur Raspberry]()

Une image Raspbian pré-configurée est disponible en téléchargement sur le dépôt github [2016-05-27-raspbian-jessie-smarthome](https://github.com/gelleouet/smarthome-resources)

Suivre la procédure suivante pour l'installer sur une carte SD : [Raspbian SD Install]( http://raspbian-france.fr/creez-carte-sd-raspbian-raspberry-pi-windows/)

La distribution est préconfiguée avec :
* Clavier et langue en français
* Module 1-Wire 
* Serveur SSH
* Application Smarthome développée en Node.JS et exécutée à chaque démarrage du Raspberry
* Monit pour détecter les arrêts de l'application Smarthome et le redémarrer automatiquement
* NGinx pour consulter facilement les logs Smarthome
