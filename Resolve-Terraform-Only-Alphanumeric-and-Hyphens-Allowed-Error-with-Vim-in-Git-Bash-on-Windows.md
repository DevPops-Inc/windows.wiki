•	The following resolution is for if you receive an error saying only alphanumeric characters and hyphens are allowed in name when running terraform apply.  
•	
![image](https://user-images.githubusercontent.com/66754143/192104386-2e8d25fc-adb6-4ed0-98ea-94cb93b199b3.png)


•	Type `vim < Terraform file >.tf` and press the “Enter” key to open the Terraform file in the Vim text editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/192104389-6cc146c2-20fa-462f-b046-44f4ca21eec4.png)


•	Press the “I” key to get into INSERT mode.  
•	
![image](https://user-images.githubusercontent.com/66754143/192104395-65e12f1d-beac-4db2-b16a-f353b0e46e69.png)


•	Use the arrow keys to move the cursor to the line the error reported was not alphanumeric or a hyphen.  
•	
![image](https://user-images.githubusercontent.com/66754143/192104539-d9f971e0-6400-4b3e-86d4-af64e3d3a7d2.png)


•	Replace the character with an alphanumeric character or a hyphen.  
•	
![image](https://user-images.githubusercontent.com/66754143/192104420-4e63c619-371f-4808-a78c-1e5550f29483.png)


•	Press “Esc” key to exit INSERT mode, type `:wq` and press the “Enter” key to save changes and exit the text editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/192104435-31e70993-9fee-436b-b273-9635c728d86e.png)


•	Type `terraform apply` and press the “Enter” key to apply the Terraform file and the error won’t appear this time around.  
•	
![image](https://user-images.githubusercontent.com/66754143/192104447-5dcc8dfb-026c-43dd-97d4-5ea8a2219812.png)

