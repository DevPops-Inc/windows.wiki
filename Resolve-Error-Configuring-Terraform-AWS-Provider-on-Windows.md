•	The following resolution is for if you receive an error configuring a Terraform AWS provider when trying to run terraform apply on Windows.  
•	
<img width="517" alt="image" src="https://user-images.githubusercontent.com/66754143/189493789-d15c6456-adad-4896-b0cb-1e72aa2482fd.png">


•	Go to the AWS console in a web browser, expand the profile menu and select “Security credentials.”  
•	
<img width="515" alt="image" src="https://user-images.githubusercontent.com/66754143/189493793-0f0dabfb-b474-4123-afd2-be38e391d228.png">


•	Expand the “Access keys (access key ID and secret access key)” menu and select “Create New Access Key.”  
•	
<img width="515" alt="image" src="https://user-images.githubusercontent.com/66754143/189493798-f572ac6b-51d7-482e-9af9-f9b83bbc24c0.png">


•	Select “Download Key File.”  
•	
<img width="515" alt="image" src="https://user-images.githubusercontent.com/66754143/189493803-40864815-ba2e-4285-b0ef-a4a3e54ff5d6.png">


•	Select “Save File” and click “OK.”  
•	
<img width="407" alt="image" src="https://user-images.githubusercontent.com/66754143/189493808-1bf73e18-1453-48a0-ae11-445d5bd377b3.png">


•	Press the Windows key, type “notepad” and select “Open.”  
•	
<img width="513" alt="image" src="https://user-images.githubusercontent.com/66754143/189493811-c3e77e7e-4f99-4ea4-8c25-389b1ef4baad.png">


•	Expand the “File” menu and select “Open.”  
•	
<img width="406" alt="image" src="https://user-images.githubusercontent.com/66754143/189493817-a57576bf-361f-4cbd-8528-4ba0706357a5.png">


•	Browse to the location of the file, expand the file menu and select “All Files.”  
•	
<img width="513" alt="image" src="https://user-images.githubusercontent.com/66754143/189493823-17e6e461-e6b6-491f-b8fd-b3916838931a.png">


•	Select the credentials file and select “Open.”  
•	
<img width="513" alt="image" src="https://user-images.githubusercontent.com/66754143/189493830-89d00bce-086f-4c3e-bbba-1538ad6be90e.png">


•	Highlight the first row and press the “Delete” key twice.  
•	
<img width="408" alt="image" src="https://user-images.githubusercontent.com/66754143/189493835-3dcf9847-32c9-4621-acb0-254fe4b87e33.png">


•	Highlight `terraform,,` and press the “Delete” key.  
•	
<img width="409" alt="image" src="https://user-images.githubusercontent.com/66754143/189493841-0a07f476-e980-4158-bb41-4bd295592d8f.png">


•	Press the “Enter” key to move the line down.  
•	
<img width="405" alt="image" src="https://user-images.githubusercontent.com/66754143/189493846-88e7de91-9d07-436e-b56c-c035ef00a542.png">


•	Press the up arrow and type `[default]`.  
•	
<img width="405" alt="image" src="https://user-images.githubusercontent.com/66754143/189493852-8d7cef39-5655-4687-b763-422a11f9d3d1.png">


•	Click on the left of the second line and type `aws_access_key_id=`.  
•	
<img width="405" alt="image" src="https://user-images.githubusercontent.com/66754143/189493857-4f68f04a-6399-440c-9810-3034205802f0.png">


•	Click on the right of the first comma, press the “Backspace” and “Enter” keys to bring the access key down one line.  
•	
<img width="408" alt="image" src="https://user-images.githubusercontent.com/66754143/189493865-6f388169-c2b8-45e6-867f-297449b237be.png">


•	Click on the left of the third line and type `aws_secret_access_key=`.  
•	
<img width="405" alt="image" src="https://user-images.githubusercontent.com/66754143/189493870-7a6ec546-966e-404d-a9c8-e3c61d0a1b86.png">


•	Scroll to the right, highlight `,https://< AWS number >.signin.aws.amazon.com/console` and press the “Backspace” key.  
•	
<img width="405" alt="image" src="https://user-images.githubusercontent.com/66754143/189493875-9cc97d16-3545-4168-b639-25ed19cc3cab.png">


•	Expand the “File” menu and select “Save As…” \
•	
<img width="509" alt="image" src="https://user-images.githubusercontent.com/66754143/189493888-5aa7ecfe-700e-4568-9752-393061332642.png">


•	Expand the “Local Disk (C:)” and “Users” menus.  
•	
<img width="408" alt="image" src="https://user-images.githubusercontent.com/66754143/189493884-5628df67-c88f-4a1b-a20d-b214908341f0.png">


•	Expand your profile menu and select “.aws” folder.  Change the filename to “credentials” in the “File name:” box and select “Save.”  
•	
<img width="514" alt="image" src="https://user-images.githubusercontent.com/66754143/189493892-85ef2cc8-4c2c-48cc-8569-044bebcb59d2.png">


•	Close the Notepad application.  
•	
<img width="405" alt="image" src="https://user-images.githubusercontent.com/66754143/189493901-59fd6f2b-6467-49e1-b12f-c394575a34d4.png">


•	Press the Windows key, type “Git Bash” and select “Open.”  
•	
<img width="512" alt="image" src="https://user-images.githubusercontent.com/66754143/189493905-79d21486-28ed-4705-af47-60329b891828.png">


•	Type `cd < Terraform file directory >` and press the “Enter” key to change directory to where the Terraform file is.  
•	
<img width="310" alt="image" src="https://user-images.githubusercontent.com/66754143/189493909-0c639851-cf9d-4111-8506-b19685a819ec.png">


•	Type `ls` and press the “Enter” key to sanity check the Terraform file is there.  
•	
<img width="468" alt="image" src="https://user-images.githubusercontent.com/66754143/189493910-8dd9b9e2-121d-459e-aa2e-082beb5ccce9.png">


•	Type `terraform init` and press the “Enter” key to initialize Terraform.  
•	
<img width="511" alt="image" src="https://user-images.githubusercontent.com/66754143/189493912-91bbd1b8-c5e5-42cb-b2e6-5b0105901acc.png">


•	Type `terraform plan` and press the “Enter” key to see the plan before going live.  
•	
<img width="516" alt="image" src="https://user-images.githubusercontent.com/66754143/189493917-6b47dd3f-6cda-4a47-8701-047b96eda8b5.png">


•	Type `terraform apply` and press the “Enter” key to apply the configuration.  
•	
<img width="515" alt="image" src="https://user-images.githubusercontent.com/66754143/189493921-e24f1738-a340-4a2a-b8cd-306b7d357054.png">


•	Type `yes` and press the “Enter” key to confirm. \
•	
<img width="468" alt="image" src="https://user-images.githubusercontent.com/66754143/189493927-fa357e98-22a8-400d-8230-cfc57f2107c3.png">

