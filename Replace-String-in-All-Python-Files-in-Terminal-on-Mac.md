•	Type `cd < directory >` and press <kbd>return</kbd> key to change directory to where your Python files are located.  
•	
![image](https://user-images.githubusercontent.com/66754143/188273522-a6be8276-04ad-4c91-9364-999f0c4bb827.png)


•	Type `ls` and press <kbd>return</kbd> key to list the contents of the directory.  
•	
![image](https://user-images.githubusercontent.com/66754143/188273527-ef4df855-6f3a-4168-91e9-d89e0d2187db.png)


•	Type `open < Python file >.py` and press <kbd>return</kbd> key to open a Python file in the default code editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/188273533-61d99cca-61d5-42dd-9b7f-eb7f517a0140.png)


•	Find the string that you wish to replace.  
•	
![image](https://user-images.githubusercontent.com/66754143/188273540-642fd34b-3d52-4219-978d-021408912adb.png)


•	Type `find . -name ‘*.py’ -print0 | xargs -0 sed -I “” ‘s/< old string >/< new string >/g’` (I used double quotes in the example because my strings contained single quotes) and press <kbd>return</kbd> key to replace a string in all Python files in the directory.  
•	
![image](https://user-images.githubusercontent.com/66754143/188273547-ca4a3bee-2645-41fb-8dde-3d47509072db.png)


•	You’ll see that the string has been replaced in your code editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/188273551-e92f311b-7a75-45b1-ab83-43c96e7ae0ec.png)

