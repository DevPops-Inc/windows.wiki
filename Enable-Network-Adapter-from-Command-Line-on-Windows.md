•	Press the <kbd>Windows</kbd> key, type “cmd” and select “Run as administrator.  
•	
<img width="600" alt="image" src="https://user-images.githubusercontent.com/66754143/212502427-601fdbfa-107a-400d-b40f-d3bd875d85c1.png">


•	Type `netsh interface show interface` and press the <kbd>Enter</kbd> key to get the network adapter(s).  
•	
<img width="500" alt="image" src="https://user-images.githubusercontent.com/66754143/212502434-e9dd5ca6-f579-4942-bdea-c352f6ec7575.png">


•	Type `netsh interface set interface < interface name > enable` and press the <kbd>Enter</kbd> key to enable the network adapter.  
•	
<img width="400" alt="image" src="https://user-images.githubusercontent.com/66754143/212502438-1398d513-a172-4b45-9932-e1215f4b26ae.png">


•	Press the up arrow twice to recall `netsh interface show interface` and press the “Enter” key to get the network adapters and the one you just enabled will show as connected.  
•	
<img width="500" alt="image" src="https://user-images.githubusercontent.com/66754143/212502442-a06fa9ec-f431-4bc6-bbd0-176238d4b6ab.png">

