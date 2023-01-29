•	Type `$filePath = “< file path >”` and press the <kbd>Enter</kbd> key twice to declare the `$filePath` variable and set its value to the desired file path.  
•	
![image](https://user-images.githubusercontent.com/66754143/215335002-3f690713-36d1-439b-bab0-2d0ef65fce02.png)


•	Type `if (Test-Path -Path $filePath)` and press the <kbd>Enter</kbd> key to test if the file path exists.  
•	
![image](https://user-images.githubusercontent.com/66754143/215335011-b74545f5-a9be-482f-9304-ef1b1ec1ed58.png)


•	Type `{` and press the <kbd>Enter</kbd> key to open the scope of the `if` statement.  
•	
![image](https://user-images.githubusercontent.com/66754143/215335018-b9da98f5-abc5-4f2b-bbdd-3ff43a406072.png)


•	Type `Clear-Content $filePath` and press the down arrow to clear contents of the file if it exists.  
•	
![image](https://user-images.githubusercontent.com/66754143/215335021-0f203f6a-1cc0-4718-b307-bce578bec869.png)


•	Press the <kbd>Enter</kbd> key to create a new line, type else and press the <kbd>Enter</kbd> key to define the else statement.  
•	
![image](https://user-images.githubusercontent.com/66754143/215335029-e457ba23-857b-42df-a4c9-277afbbc1946.png)


•	Type `{` and press the <kbd>Enter</kbd> key to open the scope of the `else` statement.  
•	
![image](https://user-images.githubusercontent.com/66754143/215335033-a0941d15-3eae-40e3-bdd2-dbb48e479217.png)


•	Type `New-Item $filePath` and press the <kbd>Enter</kbd> key to create the file if it doesn’t already exist.  
•	
![image](https://user-images.githubusercontent.com/66754143/215335035-cc3d0785-3a0f-4da6-b8d9-bfcc13f8b7e3.png)


•	Press the <kbd>Ctrl</kbd> and <kbd>S</kbd> keys to save.  
•	
![image](https://user-images.githubusercontent.com/66754143/215335046-99ffd8ac-7c85-4857-8281-90f5c5549e56.png)


•	Browse to the desired save location, type script name in the “File name:” box and select “Save.”  
•	
![image](https://user-images.githubusercontent.com/66754143/215335062-5b4e4ea9-b81e-4c62-b8cc-a5a934bf9c73.png)


•	Press the Run button.  
•	
![image](https://user-images.githubusercontent.com/66754143/215335068-e74e7811-f865-4f1a-82f8-105caa26bc5a.png)


•	The file will be created since it didn’t exist previously.  
•	
![image](https://user-images.githubusercontent.com/66754143/215335072-7c56810b-9168-4147-ac80-e5110fe4259a.png)


