•	The following resolution is for if a list is printing as a block in PowerShell.  
•	
<img width="515" alt="image" src="https://user-images.githubusercontent.com/66754143/205513333-4c41ad79-a47b-4a05-be77-241fc3c8dccb.png">


•	Open your PowerShell script in your desired code editor and go to the line where you’re printing the list.  
•	
<img width="370" alt="image" src="https://user-images.githubusercontent.com/66754143/205513347-e156bdce-5a28-4602-a549-32697d858a2b.png">


•	Replace `Write-Host $< list >` with `Write-Host ($< list > -join “`n”)` to add a carriage return to each list item.  
•	
<img width="513" alt="image" src="https://user-images.githubusercontent.com/66754143/205513342-76dfdc8e-26fc-4dfc-8d2c-d22ae9f5a0cb.png">


•	Run the script again and the list will print in a vertically stacked manner this time around.  
•	
<img width="513" alt="image" src="https://user-images.githubusercontent.com/66754143/205513356-3bedb7f9-6113-47c1-9618-50a75eed3454.png">
