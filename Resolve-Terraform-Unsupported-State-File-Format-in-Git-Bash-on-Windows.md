•	The following resolution is for if you receive the unsupported state file format error when trying to run terraform init.  
•	
![image](https://user-images.githubusercontent.com/66754143/192104878-5e339fd3-545a-40fe-a649-2143f5e433cf.png)


•	Type `ls` and press the “Enter” key to list contents of the directory.  Look for the tfstate files.  
•	
![image](https://user-images.githubusercontent.com/66754143/192104886-68b6087e-726d-489a-9194-4b4602dd8f43.png)


•	Type `rm < state file >.tfstate < state file >.tfstate.backup` and press the “Enter” key to delete the state files.  
•	
![image](https://user-images.githubusercontent.com/66754143/192104890-f6253d27-b11b-4eba-8052-51648cf158eb.png)


•	Type `terraform init` and press the “Enter” key to initialize Terraform without any errors this time around.  
•	
![image](https://user-images.githubusercontent.com/66754143/192104894-98b5c666-b856-4423-8353-e7b52b6cd80b.png)

