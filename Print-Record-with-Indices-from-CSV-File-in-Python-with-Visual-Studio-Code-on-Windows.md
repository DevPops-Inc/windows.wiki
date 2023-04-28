•	Press the <kbd>Windows</kbd> key, type “visual studio code” and select “Open.”  
•	
![image](https://user-images.githubusercontent.com/66754143/235153913-6d9ce58b-8fd3-4012-88c9-571e8d0d1165.png)


•	Press the <kbd>Ctrl</kbd> and <kbd>N</kbd> key to create a new file.  
•	
![image](https://user-images.githubusercontent.com/66754143/235153933-9811d0e8-4e43-4b76-b640-34a5ced47d93.png)


•	Select “Select a Language.”  
•	
![image](https://user-images.githubusercontent.com/66754143/235153959-35ef66db-6732-456e-9167-88f8d86ddcd9.png)


•	Type “python” in the search box and select “Python (python)” from the result.  
•	
![image](https://user-images.githubusercontent.com/66754143/235153987-7b6edad1-d129-4c0c-baab-77e5f6fd2a3c.png)


•	Type `import pandas as pd` and press the <kbd>Enter</kbd> key to import the Pandas module as the `pd` variable.  
•	
![image](https://user-images.githubusercontent.com/66754143/235154006-c1b90eae-3947-4887-a5fe-3e8e5a6471b0.png)


•	Type `from openpyxl.workbook import Workbook` and press the <kbd>Enter</kbd> key twice to import the Workbook object from the `openpyxl.workbook` module.  
•	
![image](https://user-images.githubusercontent.com/66754143/235154030-b2f9c7e7-ead0-40d4-997f-d60632dda798.png)


•	Type `df = pd.read_csv(‘< filename >.csv’, header=None)` and press the <kbd>Enter</kbd> key to declare the `df` variable and set it to read the .csv file without headers.  
•	
![image](https://user-images.githubusercontent.com/66754143/235154043-6cf08853-5ef0-4c38-a128-18300fca2eb1.png)


•	Type `df.columns = [‘< column 1 >, ‘< column 2 >’, ‘< . . . >’]` and press the <kbd>Enter</kbd> key twice to define the list of columns.  
•	
![image](https://user-images.githubusercontent.com/66754143/235154070-440b0d4a-78d0-4898-9715-b097b42b16ea.png)


•	Type `print(df.columns)` to print the columns in the TERMINAL.  
•	
![image](https://user-images.githubusercontent.com/66754143/235154085-7591fdcd-8a7c-4cf9-b79e-a75bf69770ef.png)


•	Press the <kbd>Ctrl</kbd> and <kbd>S</kbd> keys to save.  
•	
![image](https://user-images.githubusercontent.com/66754143/235154105-4b0f803f-a36f-437e-9527-6a8c1b119d8c.png)


•	Browse to the desired location, type the filename in the “File name:” box then select “Save.”  
•	
![image](https://user-images.githubusercontent.com/66754143/235154273-5aad4142-15be-4a15-8dfb-fad902ffa50f.png)


•	Press the Run button to run the Python script.  
•	
![image](https://user-images.githubusercontent.com/66754143/235154295-95fb1509-f80d-437c-a5df-7b8ab7d7d383.png)


•	The columns will print in the TERMINAL.  
•	
![image](https://user-images.githubusercontent.com/66754143/235154328-feb05366-0446-4d7f-9ac3-3ab8a0fd0b46.png)


•	Type `clear` and press the <kbd>Enter</kbd> key to clear the TERMINAL.  
•	
![image](https://user-images.githubusercontent.com/66754143/235154346-0c771a52-6931-4daa-8428-f52f088d3b23.png)


•	Return to the editor, replace `.columns` in `print(df.columns)` with `.iloc[‘< indices >’]` and press the Run button to print the desired record with the indices.  
•	
![image](https://user-images.githubusercontent.com/66754143/235154367-a4ae2b4a-f84d-479d-b319-46a29b971496.png)


•	The desired record will print in the TERMINAL.  
•	
![image](https://user-images.githubusercontent.com/66754143/235154385-bffb9b20-fca7-4018-a7b5-1cc5cc4e5076.png)
