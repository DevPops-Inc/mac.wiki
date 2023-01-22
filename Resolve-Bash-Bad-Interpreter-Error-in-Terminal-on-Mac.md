•	The following resolution is for if you receive an error about a bad interpreter when running a Bash script on Mac that was originally written on Windows.  
•	
<img width="500" alt="image" src="https://user-images.githubusercontent.com/66754143/182220411-830ce3ec-419f-42c7-9d9b-a1e98a1ccdbc.png">


•	Type `sed -i -e ‘s/\r$//’ < script name >.sh` and press <kbd>return</kbd> key to replace all of the Windows carriage returns in the script with blank spaces.  
•	
<img width="500" alt="image" src="https://user-images.githubusercontent.com/66754143/182220431-f21a72bd-34c2-407b-94d7-a67098296681.png">


•	Type `rm < script name >.sh-e` and press <kbd>return</kbd> key to delete the junk file that created.  
•	
<img width="500" alt="image" src="https://user-images.githubusercontent.com/66754143/182220441-8fc6e6cb-df5a-43bd-9705-d0679d2fb752.png">


•	Type `./< script name >.sh` and press <kbd>return</kbd> key to run it successfully this time.  
•	
<img width="500" alt="image" src="https://user-images.githubusercontent.com/66754143/182220459-ee8bf2de-3b7f-4740-aab1-dfa8f1bf02f5.png">

