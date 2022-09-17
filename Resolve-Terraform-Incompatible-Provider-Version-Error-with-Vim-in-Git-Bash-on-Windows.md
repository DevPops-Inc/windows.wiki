•	The following resolution is for if you receive the incompatible provider version error when initializing Terraform.  
•	
![image](https://user-images.githubusercontent.com/66754143/190864547-4689fc86-577f-43f6-bd0c-ad45a232d88f.png)


•	Type `vim < Terraform file >.tf` and press the “Enter” key to open the Terraform file in the Vim text editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/190865187-24e3201d-4244-46bd-900a-6da62b14406d.png)


•	Press the up arrow key until you reach the `provider “aws” {` code block on the top of the script and move the cursor on the blank space between the `region` and `version` lines.  
•	
![image](https://user-images.githubusercontent.com/66754143/190865193-fad799be-2eff-4fe6-833d-bee3f34a2749.png)


•	Press the “D” key and press the down arrow to delete the blank space and version lines.  
•	
![image](https://user-images.githubusercontent.com/66754143/190865204-2bca49aa-9fc5-4b23-9cee-1e2c527417e1.png)


•	Type `:wq` and press “Enter” key to save changes and exit the text editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/190865214-cf838a89-52f1-4267-9258-888b6301d272.png)


•	Type `terraform init` and press the “Enter” key and Terraform will initialize without the error this time.  
•	
![image](https://user-images.githubusercontent.com/66754143/190865220-01c9962d-5949-4b9a-bab4-64cda425811a.png)


