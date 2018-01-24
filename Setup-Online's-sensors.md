# Setup Online's sensors

Online's office uses Z-wave to check if coffee is brewing and if the light is on. 

## Setup Z-wave server

Follow instructions on official site: http://razberry.z-wave.me/index.php?id=24

## Add sensor to Z-way

Forward Z-Way server port to localhost:

ssh -L 8083:localhost:8083 pi@ip_here

Then go to http://localhost:8083

Login using admin and same password as on the raspberry pi.

To add new devices:

Go to:
http://localhost:8083/smarthome/#/zwave/inclusion

If device has already been added:

1. Click "Reset device". 
2. After clicking reset device click the physical button on the sensor to confirm reset.

Add new device by clicking "Start". After clicking start confirm the action by clicking the physical button on the device. 

Find new device id and add it to notipi's config. 
E.g.: `http://localhost:8083/ZAutomation/api/v1/devices/ZWayVDev_zway_7-0-50-2`.
Replace 7 with the new id. 