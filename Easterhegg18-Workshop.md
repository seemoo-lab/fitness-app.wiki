# Easterhegg 18 Workshop
In this workshop we want to introduce you Fitbit hacking. We show you how to modifiy and alter your firmware on the Fitbit Flex.

## What to do on the workshop?
* Grab a Fitbit
* Check if it still charges
* Yes? Cool, goto: [Get the encryption key](https://github.com/seemoo-lab/fitness-app/wiki/Easterhegg18-Workshop#get-the-encryption-key)
* No? No problem, goto: [Fitbit does not charge anymore](https://github.com/seemoo-lab/fitness-app/wiki/Easterhegg18-Workshop#the-fitbit-still-charges)

## Fitbit does not charge anymore
* Free the Fitbit PCB from its casing using the hot air gun at about **200 degree**. We will help you with this step. 
* The result should look similar to this, you will also have a battery and the coin cell vibration motor attached to it:

![Fitbit PCB](https://d3nevzfk7ii3be.cloudfront.net/igi/tN2Vj41X3624b2sY.standard) 

CC BY-NC-SA 3.0 ifixit.com (Sam Lionheart) 

* The next step is to use some clips to power the Fitbit, the following image shows where the Fitbits needs to beconnected to power (see + and -):

![Fitbit PCB Marked](https://raw.githubusercontent.com/seemoo-lab/fitness-app/master/gfx/Fitbit_Flex_PCB.png)

* After connecting the Fitbit to the power supply you should be able to see it blinking, now you can continue with  [getting the encryption key.](https://github.com/seemoo-lab/fitness-app/wiki/Easterhegg18-Workshop#get-the-encryption-key)

## Get the encryption key
* Start our Fitness app
* Search for your Fitbit (this step can be a bit problematic, look for the MAC address)
<img src="https://raw.githubusercontent.com/seemoo-lab/fitness-app/master/gfx/Screenshot_20180330-145121.png" width="200">

* After connecting to the Fitbit your screen should look like this:
<img src="https://raw.githubusercontent.com/seemoo-lab/fitness-app/master/gfx/Screenshot_20180330-141413.png" width="200">

## Flash a new firmware to the Fitbit
* Download our [prebuild image](https://github.com/seemoo-lab/fitness-firmware/raw/master/prebuild/flexFlashAll.bin) and push it to your Android phone (using ADB for example). 

* Use the "Upload&Encrypt from Firmware FLASH Binary" option to upload the new firmware.
<img src="https://raw.githubusercontent.com/seemoo-lab/fitness-app/master/gfx/upload_fw.png" width="200">