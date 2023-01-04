•	The following resolution is for if you receive an error saying your system requires SMB2 or higher when trying to connect to a network share.  
•	
![image](https://user-images.githubusercontent.com/66754143/188520888-9c42cebf-3fd8-46eb-8ae3-320a369e80e6.png)


•	Press the <kbd>Windows</kbd> key, type “powershell” in the search box, and select “Run as Administrator.”  
•	
![image](https://user-images.githubusercontent.com/66754143/188520892-a17c3d70-3b24-4303-96b2-801dc47981e9.png)


•	Type `Get-SmbServerConfiguration | Select EnableSMB2Protocol` and press <kbd>Enter</kbd> key to get current SMB2 protocol configuration.  
•	
![image](https://user-images.githubusercontent.com/66754143/188520907-a1b60d74-3315-4682-bcce-ed83ddbcfd1a.png)


•	It should return `True`.  
•	
![image](https://user-images.githubusercontent.com/66754143/188520931-9a73bab7-c644-44a9-934e-df7b0c15a1bb.png)


•	Press the <kbd>Windows</kbd> key again, type “windows features” in the search box, and select “Open.”  
•	
![image](https://user-images.githubusercontent.com/66754143/188520951-3d515bd3-70b2-4744-95fc-033f9a9e3781.png)


•	Scroll down and select the checkbox for “SMB 1.0/CIFS File Sharing Support” then click “OK.”  
•	
![image](https://user-images.githubusercontent.com/66754143/188520959-980bb3e6-2ba1-49ac-abf7-faffc9bb810a.png)


•	Select “Restart now.”  
•	
![image](https://user-images.githubusercontent.com/66754143/188520972-081e0ad6-a416-482b-bcca-4d070d65ce75.png)


•	Log back into your profile when your PC comes back up.  
•	
![image](https://user-images.githubusercontent.com/66754143/188520977-31ff01a5-e908-4ef6-b0a7-43c61774891f.png)


•	Press <kbd>Windows</kbd> and <kbd>R</kbd> keys to launch Run, type the pathway to your desired network share in the “Open” box, and select “OK.”  
•	
![image](https://user-images.githubusercontent.com/66754143/188520984-9f3d656f-0e0f-4be4-a032-5ff881015de9.png)


•	This time the network share will connect without any errors.  
•	
![image](https://user-images.githubusercontent.com/66754143/188520991-222370fb-82fb-4449-a145-97eac32df2e6.png)


