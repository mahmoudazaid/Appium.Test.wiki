## What are the essentials for writing the Appium tests?
### 1. Driver 
*  *   It provides a set of APIs to write your Apium tests. it then sends the commands to the HTTP server for processing.
### 2. Sessions 
* * All Appium tests need a session for execution. So, first of all, you have to create it. Close it after the automation ends.

### 3. Capabilities 
* * Desired capabilities are a set of keys and values sent to the Appium server to tell the server what kind of automation session we're interested in starting up. 
* * like you have to set Chrome driver path to start executing tests in a Chrome browser. Similarly, here you need to define params like **PlatformName**, **PlatformVersion**, **DeviceName**

### 4. Commands
* * There are action words which you use in test steps while you write test cases. Appium has a rich set of commands. Read their syntax and purpose from its online documentation