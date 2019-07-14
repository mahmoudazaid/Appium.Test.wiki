We need a virtual device to run our tests, in this lesson we will Setup the first virtual device

## Create Android Virtual Device
#### 1. Open Adroid Studio
#### 2. Open AVD Manager
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/AVD_Setup_1.png)
#### 3. Click _Create Virtual Devices..._
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/AVD_Setup_2.png)
#### 4. Chosse the device you need ex. Nexus 6P, then click _Next_
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/AVD_Setup_3.png)
#### 5. Select system image, if it's not downloaded then Download it
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/AVD_Setup_4.png)
#### 6. Wait untill the image downloaded then click _Finish_
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/AVD_Setup_4.png)
#### 7. After the image downloaded click _Next_
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/AVD_Setup_6.png)
#### 8. Name your virtual device and click _Finish_ (Note: the best naming for device naming as one Word)
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/AVD_Setup_7.png)
#### 9. Now run your virtual Device
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/AVD_Setup_8.png)
#### 10. Finally the device will be opened
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/AVD_Setup_9.png)

## If your BIOS VT-x is disabled then you need to enable it
#### 1. Restart your machine and enter to BIOS by clicking _F8_ or _ESC_
#### 2. Enter to BIOS> Advanced> Enable `Virtual Technology(VTx)`
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/VTx_1.jpg)
#### 3. Open Main>Save Changes and Exit
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/VTx_2.jpg)
#### 4. Choose Yes
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/VTx_3.jpg)

## How to Open AVD from CMD
1. Open CMD and navigate to emulator folder inside SDK ` cd C:\Users\mabuzaid\AppData\Local\Android\Sdk\emulator`
2. Run `>emulator.exe -avd Device_Name`
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/CMD_AVD.png)