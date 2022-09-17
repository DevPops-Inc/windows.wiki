•	The following resolution is for if you receive the incompatible provider version error when initializing Terraform.  
•	
![image](https://user-images.githubusercontent.com/66754143/190864547-4689fc86-577f-43f6-bd0c-ad45a232d88f.png)


•	Type `vim < Terraform file >.tf` and press the “Enter” key to open the Terraform file in the Vim text editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/190864555-ae07fea6-1bfd-4ef9-ac75-fd3783ae203c.png)


•	Press the up arrow key until you reach the `provider “aws” {` code block on the top of the script and move the cursor on the blank space between the `region` and `version` lines.  
•	
![image](https://user-images.githubusercontent.com/66754143/190864558-a7d7a1f6-cedd-4c36-92d6-6edc135a244c.png)


•	Press the “D” key and press the down arrow to delete the blank space and version lines.  
•	
![image](https://user-images.githubusercontent.com/66754143/190864564-e358b8c8-fbd6-4c69-82f3-c8be79401626.png)


•	Type `:wq` and press “Enter” key to save changes and exit the text editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/190864572-2dcedb52-2aca-4f73-acb0-99bd7f8cf36f.png)


•	Type `terraform init` and press the “Enter” key and Terraform will initialize without the error this time.  
•	
![image](https://user-images.githubusercontent.com/66754143/190864576-81df1224-4c94-4db4-b4c5-5135be3089f1.png)

