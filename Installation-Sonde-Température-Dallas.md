### Détection des sondes OneWire

En suivant la procédure de configuration du Raspberry, celui-ci va détecter automatiquement les nouvelles sondes Dallas connectées sur le port GPIO04. Le port GPIO04 est le port par défaut pour le driver OneWire

Le programme `smarthome-raspberry` (nodejs) va lui associer détecter les nouvelles sondes et les envoyer au serveur smarthome. Il ne vous restera qu'à les identifier avec un libellé compréhensible (ex : sonde chambre). Le périphérique sera créé avec son adresse MAC qui est unique pour chaque sonde.

[Retourner à l'application SmartHome](https://www.jdevops.com)