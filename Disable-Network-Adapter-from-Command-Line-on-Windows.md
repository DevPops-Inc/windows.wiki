•	Press the <kbd>Windows</kbd> key, type “cmd” and select “Run as administrator.  
•	
<img width="600" alt="image" src="https://user-images.githubusercontent.com/66754143/212485695-dc4cc6ce-fcb4-43be-8905-1c8a290c13c4.png">


•	Type `netsh interface show interface` and press the <kbd>Enter</kbd> key to get the network adapter(s).  
•	
<img width="500" alt="image" src="https://user-images.githubusercontent.com/66754143/212485701-e738adb0-2c74-4b85-9f76-8d78bc351732.png">


•	Type `netsh interface set interface < interface name > disable` and press the <kbd>Enter</kbd> key to disable the network adapter.  
•	
<img width="400" alt="image" src="https://user-images.githubusercontent.com/66754143/212485703-5abf8921-b65e-4589-99ee-f9dbcabf12c4.png">


•	Press the up arrow twice to recall `netsh interface show interface` and press the <kbd>Enter</kbd> key to get the network adapters and the one you just disabled will show as disconnected.  
•	
<img width="500" alt="image" src="https://user-images.githubusercontent.com/66754143/212485704-b1c5bf41-1b85-4f3f-9ced-cf532b586056.png">

