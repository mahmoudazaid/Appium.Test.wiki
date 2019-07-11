After we installed the Android SDK Environment Kit we need to set up the environment variable for window

#### 1. Right-clicking on _**MyComputer**_ and choosing _**Properties**_.
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Android_Environment_Path_1.png)
#### 2. Choose _**Advanced system settings**_.<br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Android_Environment_Path_2.png)
#### 3. Under the _**Advanced**_ tab Choose the _**Environment Variable…**_ option.<br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Android_Environment_Path_3.png)
#### 4. Select _**New**_ In the _**System variables**_.<br/>
https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Android_Environment_Path_4.png
#### 5. Define the Variable name as `ANDROID_HOME` and Variable value as `C:\Users\mabuzaid\AppData\Local\Android\Sdk`.<br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Android_Environment_Path_5.png)
### 6. Setting the PATH Variable select it and choose the Edit option.<br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Android_Environment_Path_6.png)
#### 7. Click New and enter in the editor `%ANDROID_HOME%\tools` or `C:\Users\mabuzaid\AppData\Local\Android\Sdk\tools`. <br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Android_Environment_Path_7.png)
#### 8. Click New and enter in the editor `%ANDROID_HOME%\platform-tools` or `C:\Users\mabuzaid\AppData\Local\Android\Sdk\platform-tools`. <br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Android_Environment_Path_8.png)
#### 9. Click New and enter in the editor `%ANDROID_HOME%\tools\bin` or `C:\Users\mabuzaid\AppData\Local\Android\Sdk\tools\bin`. <br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Android_Environment_Path_9.png)