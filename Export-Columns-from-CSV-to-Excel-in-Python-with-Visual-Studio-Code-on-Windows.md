•	Press the <kbd>Windows</kbd> key, type “visual studio code” and select “Open.”  
•	
![image](https://user-images.githubusercontent.com/66754143/232314475-dc88fec5-7558-4c8a-86fe-c3241ed918c1.png)


•	Press the <kbd>Ctrl</kbd> and <kbd>N</kbd> key to create a new file.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314478-dcb3e218-bdb2-42d5-ac86-b62ec9e61482.png)


•	Select “Select a Language.”  
•	
![image](https://user-images.githubusercontent.com/66754143/232314482-f63f7e72-5e19-40a0-b99a-01c92d64aa20.png)


•	Type “python” in the search box and select “Python (python)” from the result.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314488-e7a36cd3-00d5-41bf-a880-7d647f8b8849.png)


•	Type `import pandas as pd` and press the <kbd>Enter</kbd> key to import the Pandas module as pd variable.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314492-55efe337-222f-4ef4-b879-0c5404ae6b5f.png)


•	Type `from openpyxl.workbook import Workbook` and press the <kbd>EnterK</kbd> key twice to import the `Workbook` object from the `openpyxl.workbook` module.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314500-fc18d22e-1889-49b4-a883-e603ec8b8265.png)


•	Type `df = pd.read_csv(‘< filename >.csv’, header=None)` and press the <kbd>Enter</kbd> key to declare the `df` variable and set it to read the .csv file without headers.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314504-47f763e7-3b45-447b-a6d1-c6e72eba1df1.png)


•	Type `df.columns = [‘< column 1 >, ‘< column 2 >’, ‘< . . . >’]` and press the <kbd>Enter</kbd> key twice to define the list of columns.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314514-612429ba-842f-4c19-890a-bbb645f07fd6.png)


•	Type `print(df.columns)` to print the columns in the TERMINAL.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314520-9009a1f5-2f25-415a-8b55-12a64314ea85.png)


•	Press the <kbd>Ctrl</kbd> and <kbd>S</kbd> keys to save.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314535-8860869b-6170-4ab2-ad8f-636772a91fe1.png)


•	Browse to the desired location, type the filename in the “File name:” box then select “Save.”  
•	
![image](https://user-images.githubusercontent.com/66754143/232314574-89e506e8-55a1-4d58-a83b-b20e7078e78e.png)


•	Press the Run button to run the Python script.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314568-7bfe8eb5-e104-4a17-a299-958b66b024b7.png)


•	The columns will print in the TERMINAL.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314587-e3f63f58-8e20-4431-add2-ce7df19bdf7e.png)


•	Type `clear` and press the <kbd>Enter</kbd> key to clear the TERMINAL.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314594-c1b6d383-38cc-4796-b01e-ea3adaf17e16.png)


•	Return to the editor, replace `print(df.columns)` with `wanted_values = df[[‘< column 1 >, ‘< column 2 >’, ‘< . . . >’]]` and press the <kbd>Enter</kbd> key to declare the `wanted_values` variable and set its value to the columns you wish to export to an Excel file.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314600-ab9d14c0-d849-48dc-8073-e5b814ead9c2.png)


•	Type `stored = wanted_values.to_excel(‘< filename >.xlsx’, index=None)` to export the desired columns to an Excel file.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314603-1d78b087-cf74-4ef1-b1cc-d277166f357e.png)


•	Press the Run button.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314612-17eeecaf-9be5-45f3-9e2a-df884f5deb1b.png)


•	Browse to the file location in the File Explorer and double-click the exported Excel file.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314619-fa6869d6-c867-4535-bc53-769f356389c2.png)


•	The Excel file will open with the values of the columns that you wanted.  
•	
![image](https://user-images.githubusercontent.com/66754143/232314622-381aa825-47d4-49b2-a1bb-33e576e1349a.png)
