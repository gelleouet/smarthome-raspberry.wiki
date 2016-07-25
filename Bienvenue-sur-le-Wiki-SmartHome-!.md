[Retourner à l'application SmartHome](https://www.jdevops.com/smarthome)

# Sommaire

## [1. Installation sur Raspberry]()

Une image Raspbian pré-configurée est disponible en téléchargement sur le dépôt github [2016-05-27-raspbian-jessie-smarthome](https://drive.google.com/open?id=0B7zpduiD9LUfZkYyN0JiTFg2RUU)

Suivre la procédure suivante pour l'installer sur une carte SD : [Raspbian SD Install]( http://raspbian-france.fr/creez-carte-sd-raspbian-raspberry-pi-windows/)

La distribution est préconfiguée avec :
* Clavier et langue en français
* Module 1-Wire 
* Serveur SSH
* Application Smarthome développée en Node.JS et exécutée à chaque démarrage du Raspberry
* Monit pour détecter les arrêts de l'application Smarthome et le redémarrer automatiquement
* Nginx pour consulter facilement les logs Smarthome

Pour finaliser l'installation, il faut renseigner les informations de connexion à l'application Web. Pour cela, je n'ai pas encore de moyen facile, il faut se connecter en SSH et en root exécuter la commande suivante :
`/opt/smarthome/config.sh`

Renseigner votre adresse mail, le "applicationId" que vous trouvez sur votre page profil smarthome et optionnellement le modèle du Raspberry. Redémarrez le Raspberry.
