•	The following resolution is for if the Microsoft Store launches whenever you call Python from a command line.  
•	
![image](https://user-images.githubusercontent.com/66754143/211200560-13e15b12-63be-4b61-83e3-8f8d48d78731.png)


•	Press the <kbd>Windows</kbd> key, type “apps” and select “Open.”  
•	
![image](https://user-images.githubusercontent.com/66754143/211200572-981d40eb-c0f3-4229-ac2b-ef48ea9dfa07.png)


•	Scroll down to Python, select it and click “Uninstall.”  
•	
![image](https://user-images.githubusercontent.com/66754143/211200753-d0677b9b-ff8b-4332-8e6d-732b51b26e79.png)


•	Select “Uninstall” again.  
•	
![image](https://user-images.githubusercontent.com/66754143/211200761-398ad40f-6ac5-4b8c-bfd0-aa4d62fc9ff4.png)


•	Close “Apps & features.”  
•	
![image](https://user-images.githubusercontent.com/66754143/211200866-d4e6bf55-5b42-407f-872e-4990f7b9a9db.png)




•	Go to https://www.python.org/downloads/ in a web browser and select “Download Python < latest version >.”  
•	![image](https://user-images.githubusercontent.com/66754143/211200779-3ff24d31-ca41-4401-bd0e-0fd210e12d93.png)



•	Select the Python installer after it finishes downloading.  
•	![image](https://user-images.githubusercontent.com/66754143/211200788-1e083408-8e1b-4c0d-9035-7dd52bcc2121.png)


•	Select “Add python.exe to PATH” then click “Install Now.”  
•	![image](https://user-images.githubusercontent.com/66754143/211200795-4e3c24ef-e2bc-490c-b95a-5daa9afe8e68.png)



•	Select “Close.”  
•	![image](https://user-images.githubusercontent.com/66754143/211200804-abebd673-aa2e-41f5-aa89-fe2231f3a933.png)

•	Press the <kbd>Windows</kbd> key, type “powershell” and select “Run as administrator.”  
•	
![image](https://user-images.githubusercontent.com/66754143/211200897-b7444742-f022-42f7-b4be-e2fea50f8f44.png)


•	Type `python` and press the <kbd>Enter</kbd> key to sanity check the installation.  
•	
![image](https://user-images.githubusercontent.com/66754143/211200905-53e66f66-80f8-4bf9-8bec-f2d023597a49.png)


•	Type `exit()` or `quit()` and press the <kbd>Enter</kbd> key to exit the Python interactive shell.  
•	
![image](https://user-images.githubusercontent.com/66754143/211200908-68689293-545d-45b3-be95-ce2cd82ec1c4.png)


•	Type `New-Item -ItemType file python3.ps1` and press the <kbd>Enter</kbd> key to create an `python3.ps1` file.  
•	
![image](https://user-images.githubusercontent.com/66754143/211200916-16f252ba-187b-484d-824f-1714bbe6ff52.png)


•	Type `notepad python3.ps1` and press the <kbd>Enter</kbd> key to open the `python3.ps1` file in the Notepad application.  
•	
![image](https://user-images.githubusercontent.com/66754143/211200923-84370e82-ab94-4f4f-a616-140383b4e382.png)


•	Type "python."  
•	
![image](https://user-images.githubusercontent.com/66754143/211200927-a0a352c2-bae4-41dd-8417-627d0cd87a42.png)


•	Expand the “File” menu and select “Save” or press the <kbd>Ctrl</kbd> and <kbd>S</kbd> keys to save.  
•	
![image](https://user-images.githubusercontent.com/66754143/211200931-3484e2f5-475a-4d77-ae50-a46a37073f2f.png)


•	Close the Notepad application.  
•	
![image](https://user-images.githubusercontent.com/66754143/211200935-bc76805d-25b1-4d26-8a3a-a9fcfa352a7c.png)


•	Press the <kbd>Windows</kbd> key, type “env” and select “Open.”  
•	
![image](https://user-images.githubusercontent.com/66754143/211200941-47cb0d09-b7f0-4e05-94b7-069609d1d950.png)


•	Select “Environment Variables…” \
•	
![image](https://user-images.githubusercontent.com/66754143/211201215-71dc0a57-4a78-4c8d-8122-5bc3fd4a47d7.png)


•	Select “Path” in the “User variables for < user >” window and click “Edit.”  
•	
![image](https://user-images.githubusercontent.com/66754143/211201225-d5f4c8f3-18cb-4117-af8f-3750ca7371d2.png)


•	Select “New.”  
•	
![image](https://user-images.githubusercontent.com/66754143/211201227-582c94f4-eb1f-4247-b07a-e8dd25ab98ee.png)


•	Type “C:\Windows\System32\python3.ps1”.  
•	
![image](https://user-images.githubusercontent.com/66754143/211201235-8d23fd34-1e93-4ad2-9ae0-3890a2c9fdeb.png)


•	Press “Move Up” multiple times until “C:\Windows\System32\python3.ps1” is at the top.  
•	
![image](https://user-images.githubusercontent.com/66754143/211201240-1bda3a05-8b51-44c9-88d6-541109779a50.png)


•	Select “OK.”  
•	
![image](https://user-images.githubusercontent.com/66754143/211201244-97b0e2e9-34f7-4ded-b15c-43202a02766b.png)


•	Select “OK” again.  
•	
![image](https://user-images.githubusercontent.com/66754143/211201247-cfd2b7eb-5665-42b6-8f9e-2147b056fb94.png)


•	Select “OK” again.  
•	
![image](https://user-images.githubusercontent.com/66754143/211201255-a0b8bbdf-5695-4e20-8d7b-9e3b4f2230c9.png)


•	Return to PowerShell, type `python3` and press the <kbd>Enter</kbd> key to you will get into the Python interactive shell without the Windows Store launching this time around.  
•	
![image](https://user-images.githubusercontent.com/66754143/211201260-88ce0691-aecc-4d5b-a81d-1e57dddc7517.png)

