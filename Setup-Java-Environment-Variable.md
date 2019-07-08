After we installed the JDK we need to set up the Java environment variable for windows
#### 1. Right-clicking on _**MyComputer**_ and choosing _**Properties**_.
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Java_Environment_Path_1.png)<br/>
#### 2. Choose _**Advanced system settings**_.<br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Java_Environment_Path_2.png)
#### 3. Under the _**Advanced**_ tab Choose the _**Environment Variable…**_ option.<br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Java_Environment_Path_3.png)
#### 4. Select _**New**_ In the _**System variables**_.<br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Java_Environment_Path_4.png)
#### 5. Define the Variable name as `JAVA_HOME` and Variable value as `C:\Program Files\Java\jdk-12.0.1`.<br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Java_Environment_Path_5.png)
### 6. Setting the PATH Variable select it and choose the Edit option.<br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Java_Environment_Path_6.png)
#### 7. Click New and enter in the editor `%JAVA_HOME%\bin` or `C:Program Files\Java\jdk-12.0.1\bin`. <br/>
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Java_Environment_Path_7.png)
#### 8. Now go to _**Start**_ and type _**cmd**_ in the _**Run**_ and hit _**Enter**_. It will launch the Command Prompt. Type `java -version`, it will display the following information.
![](https://github.com/mahmoudazaid/Appium.Test/blob/master/Images/Java_Environment_Path_8.png)
