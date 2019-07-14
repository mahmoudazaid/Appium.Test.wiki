As we discussed before, Picks a command from the code and sends it in the form of JSON via an HTTP request to the Appium server, So how we could connect between code and Appium we need to define the Capabilities, we will describe in the next few steps how we could define the desired capabilities

#### 1. Open Appium Server > Set the Host IP > Start Server
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Appium_Server_1.png)
#### 2. Check the server URL
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Appium_Server_2.png)
#### 3. Start Inspection Session
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Appium_Server_3.png)
#### 4. Open Desired Capabilities Documentation
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Appium_Server_4.png)
#### 5. Check General Capabilities
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Desired_Capabilities.png)
#### 6. Write the below Code in the your project to define the driver
```
// Creating instance of Appium Driver
 AppiumDriver<IWebElement> driver;

// Define the capabilities 
DesiredCapabilities cap = new DesiredCapabilities();
cap.SetCapability("platformName", "Android");
cap.SetCapability("platformVersion", "7.1.1");
cap.SetCapability("deviceName", "Nexus6p");
cap.SetCapability("app", "D:\\Repository\\Appium.Test\\APKs\\elmenus.apk");          

// Open the driver with DesiredCapabilities
driver = new AndroidDriver<IWebElement>(new Uri("http://127.0.0.1:4723/wd/hub"),cap);
```