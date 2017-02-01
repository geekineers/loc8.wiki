1. Make sure LOC8 Client is installed on your mobile device (iOS or Android).
2. Launch LOC8 Client and you should see the settings screen. Take note of your device identifier.  
![Mobile App - Settings](https://github.com/geekineers/loc8/blob/master/img/loc8-test-client-off.png)
3. Login to your test server [Test Server: Creating an account](https://github.com/geekineers/loc8/wiki/Test-Server:-Creating-an-account). And click on the `**+**` icon, on the upper-left corner.
![Home - Add Device](https://github.com/geekineers/loc8/blob/master/img/loc8-test-server-home.png)
4. Input a label for the device and the device identifier from the mobile app. Click on **Save**.
![Add Device](https://github.com/geekineers/loc8/blob/master/img/loc8-test-server-add-new-device.png)
5. The device should appear as inactive on the list of devices on the upper-left side.
![Device List](https://github.com/geekineers/loc8/blob/master/img/loc8-test-server-list-new-device.png)
6. On your mobile app, you can adjust the frequency of sending your location (unit is in seconds). Toggle service status to **On**. Make sure you allow location services for the app (Steps for activating location services may vary for iOS and Android).
![Mobile App - Settings](https://github.com/geekineers/loc8/blob/master/img/loc8-test-client-on.png)
7. On your mobile app, go to the status screen. Location updates should log.
![Mobile App - Status](https://github.com/geekineers/loc8/blob/master/img/loc8-test-client-status.png)
8. On the test server, the device status should change to active and a marker should appear. showing the location of the device. 
![Tracking Active](https://github.com/geekineers/loc8/blob/master/img/loc8-test-server-tracking-active.png)
