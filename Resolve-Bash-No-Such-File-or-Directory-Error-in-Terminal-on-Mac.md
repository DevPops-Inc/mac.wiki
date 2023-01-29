•	The following resolution is for if you receive a “No such file or directory” error when running a Bash script on Mac that was originally written on Windows.  
•	
<img width="400" alt="image" src="https://user-images.githubusercontent.com/66754143/182259359-07990724-f54a-40d0-8df1-e5a3f08bfba5.png">


•	Type `sed -i -e ‘s/\r$//’ < script name >.sh` and press the <kbd>return</kbd> key to replace all of the Windows carriage returns in the script with blank spaces.  
•	
<img width="500" alt="image" src="https://user-images.githubusercontent.com/66754143/182259371-f4b9220b-a2e4-4247-96cd-40601317d17a.png">


•	Type `rm < script name >.sh-e` and press the <kbd>return</kbd> key to delete the junk file that created.  
•	
<img width="500" alt="image" src="https://user-images.githubusercontent.com/66754143/182259376-8a124338-4ae5-4456-8a89-a532c8833353.png">


•	Type `./< script name >.sh` and press the <kbd>return</kbd> key to run it successfully this time.  
•	
<img width="500" alt="image" src="https://user-images.githubusercontent.com/66754143/182259387-78fb6aa8-5f36-489e-9096-373bea5153a1.png">

