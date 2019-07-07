* Appium is an HTTP server written in node.js which creates and handles multiple WebDriver sessions for different platforms like iOS and Android.

* Appium starts a “test case” on the device that spawns a server and listens for proxies commands from the main Appium server. 

## Vendor-Provided Frameworks we use are:
1. iOS 9.3 and above: Apple's XCUITest
2. iOS 9.3 and lower: Apple's UIAutomation
3. Android 4.2+: Google's UiAutomator/UiAutomator2
4. Android 2.3+: Google's Instrumentation. (Instrumentation support is provided by bundling a separate project, Selendroid)
5. Windows: Microsoft's WinAppDriver

## How Appium works in iOS?
1. Picks a command from the code like (Element.click) and sends it in form of JSON via an HTTP request to the Appium server. 
2. Appium server sends this command to the Instruments command server.
3. Instruments command client pick up the commands from Instruments command server.
4. Instruments command client execute it in bootstrap.js within the iOS instrument's environment. 
5. Once the command is executed the command client sends back the message to the Appium server.
### This cycle keeps going till the time all the commands get executed.
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/AppiumIOS.png)
## How Appium works in Android?
1. Picks a command from the code like (Element.click) and sends it in form of JSON via an HTTP request to the Appium server. 
2. Appium server sends this command to the Instruments command server.
3. UIAutomator executes it in bootstrap.jar. 
4. Once the command is executed the command, the bootstrap.jar sends back the message to the UIAutomator.
5. UIAutomator sends the result to the Appium server and the Appium server sends it to the app client.
### This cycle keeps going till the time all the commands get executed.
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/AppiumAndroid.png)