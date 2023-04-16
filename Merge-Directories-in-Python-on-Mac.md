•	Type `python3` and press the <kbd>return</kbd> key to get into the Python interactive shell.  
•	
![image](https://user-images.githubusercontent.com/66754143/232313295-bb2c432e-a9a6-467d-b0e1-19b1e63be597.png)


•	Type `import os, shutil` and press the <kbd>return</kbd> key to import the `os` and `shutil` modules.  
•	
![image](https://user-images.githubusercontent.com/66754143/232313291-784a28f1-dd4a-4204-841a-3d850499c849.png)


•	Type `from pathlib import Path` and press the <kbd>return</kbd> key to import the `Path` object from the `pathlib` module.  
•	
![image](https://user-images.githubusercontent.com/66754143/232313284-a6db13ab-55d0-4f0b-a396-b15ae4380272.png)


•	Type `< source directory > = Path(“< source directory >”)` and press the <kbd>return</kbd> key to set the source directory.  
•	
![image](https://user-images.githubusercontent.com/66754143/232313274-34de4e10-0ea1-49c8-a041-58ae8ad66e28.png)


•	Type `< destination directory > = Path(“< destination directory >”)` and press the <kbd>return</kbd> key to set the destination directory.  
•	
![image](https://user-images.githubusercontent.com/66754143/232313270-348e6f55-6a46-46fe-88bd-54cc1d823dbd.png)


•	Type `os.listdir(< source directory >)` and press the <kbd>return</kbd> key to list the contents of the source directory.  
•	
![image](https://user-images.githubusercontent.com/66754143/232313264-32a0296b-ed82-475a-9d09-dbb40bbe22e1.png)


•	Type `os.listdir(< destination directory >)` and press the <kbd>return</kbd> key to list the contents of the destination directory.  
•	
![image](https://user-images.githubusercontent.com/66754143/232313254-ab6713d3-a934-4cec-a863-d381a7f89841.png)


•	Type `shutil.copytree(< source directory >, < destination directory >, dirs_exist_ok = True)` and press the <kbd>return</kbd> key to merge the files from the source directory into the destination directory.  
•	
![image](https://user-images.githubusercontent.com/66754143/232313247-ab375c07-bb9c-4052-93a9-150ba0295718.png)


•	Type `os.listdir(dir2)` and press the <kbd>return</kbd> key to list the contents of the destination directory and you will see it now contains the files from the source directory and the files that were there before the merge.  
•	
![image](https://user-images.githubusercontent.com/66754143/232313238-2340a436-db54-4ce2-8351-61ee8ed56378.png)


•	Type `exit()` or quit`()` and press the <kbd>return</kbd> key to exit the Python interactive shell and return to the UNIX-like shell.  
•	
![image](https://user-images.githubusercontent.com/66754143/232313234-680d1e1c-58e0-4a24-bd2b-34a188109879.png)
