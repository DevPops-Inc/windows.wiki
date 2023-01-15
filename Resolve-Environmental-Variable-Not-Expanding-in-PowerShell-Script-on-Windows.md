•	The following resolution is for if an environment variable won’t expand in a PowerShell script.  
•	
<img width="600" alt="image" src="https://user-images.githubusercontent.com/66754143/212502672-707f8a50-6895-4890-96e5-b7c3945cfff9.png">



•	Open the PowerShell script in your desired code editor then go to before you return the variable that contains the environment variable and press the <kbd>Enter</kbd> key to create a new space.  
•	
<img width="600" alt="image" src="https://user-images.githubusercontent.com/66754143/212502590-0c5366c1-1aed-4bfb-87b5-78feef45f3de.png">


•	Type `$< variable > = $ExecutionContext.InvokeCommand.ExpandString($< variable >)` to expand the environment variable and save the value in a variable.  
•	
<img width="600" alt="image" src="https://user-images.githubusercontent.com/66754143/212502596-a0ecfa91-e27e-4f72-b733-2642229132ea.png">


•	Run the PowerShell script again.  
•	
<img width="600" alt="image" src="https://user-images.githubusercontent.com/66754143/212502599-fa76c586-1aed-4aba-8a5d-56605416e924.png">


•	The environment variable will expand this time around.  
•	
<img width="600" alt="image" src="https://user-images.githubusercontent.com/66754143/212502601-ae270eff-41e9-4ee3-9ca4-a30c16d5adc2.png">

