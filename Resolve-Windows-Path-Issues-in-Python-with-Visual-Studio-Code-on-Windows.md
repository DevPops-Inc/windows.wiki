•	The following resolution is for resolving Windows path issues in Python.  
•	
![image](https://user-images.githubusercontent.com/66754143/221417656-f717054e-5494-4e78-8392-b0d938d9b585.png)


•	Go to up the `import` statements, press the <kbd>Enter</kbd> key to create a new line and type `from pathlib import PureWindowsPath` to import the `PureWindowsPath` object from the `pathlib` module.  
•	
![image](https://user-images.githubusercontent.com/66754143/221417662-4a42eafb-5d98-4cb5-afca-147464fe6510.png)


•	Go down to the Windows path you’re trying to use and wrap `PureWindowsPath()` around the path.  
•	
![image](https://user-images.githubusercontent.com/66754143/221417670-67af15b2-effe-4407-9bbf-f9dd42f33364.png)


•	Replace the backslashes `\` with forward slashes `/` to eliminate any annoying escape character issues.  
•	
![image](https://user-images.githubusercontent.com/66754143/221417679-1e948bf4-f187-4d18-8a35-906510b5b3e3.png)


•	Press the Run button and the script will run without any Windows path issues this time around.  
•	
![image](https://user-images.githubusercontent.com/66754143/221417684-5f4ece55-bebb-45d2-95b6-cff6e26b3e5c.png)
