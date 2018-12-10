## Template

{   
     "username" : "insert_here_username",  
     "applicationKey" : "insert_here_application_id",  
     "applicationHost" : "https://www.jdevops.com/smarthome",  
  "agentModel" : "Raspberry Pi",  
  "mac": "insert_here_mac",  
  "gpioPorts": {  
        "gpio17": {},  
        "gpio18": {},  
        "gpio22": {},  
        "gpio23": {},  
        "gpio24": {},  
        "gpio25": {},  
        "gpio27": {}  
  },  
  "i2c": {  
    "bus": null,  
    "bme280": {  
      "address": null  
    }  
  },  
  "zwavePort": "/dev/ttyUSB10",  
  "arduinoPort": "/dev/ttyUSB11",  
  "rfxcomPort": "/dev/ttyUSB12",  
  "teleinfoPort": "/dev/ttyUSB0",  
  "frequences": {  
    "smarthome.automation.deviceType.Temperature": 300,  
    "smarthome.automation.deviceType.Humidite": 300,  
    "smarthome.automation.deviceType.TeleInformation": 300,  
    "smarthome.automation.deviceType.Compteur": 300  
  }  
}  

## GPIO

## I2C

## RFXCom

## ZWave

## Teleinfo TIC

Test d'un port pour relever les trames
> stty -F /dev/ttyAMA0 1200 sane evenp parenb cs7 -crtscts  
> cat /dev/ttyUSB0

## Arduino
