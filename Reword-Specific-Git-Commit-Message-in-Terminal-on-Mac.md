•	The following resolution is for rewording a specific Git commit.  
•	
![image](https://user-images.githubusercontent.com/66754143/234029717-84a53bc9-62e3-4536-b658-9e93e587b0f6.png)


•	Type `git rebase -i HEAD~< number of last commits >` and press the <kbd>return</kbd> key to interactively rebase the desired number of previous commits.  
•	
![image](https://user-images.githubusercontent.com/66754143/234029744-615087ac-d85a-4501-bd3b-7faa9580ce18.png)


•	Pres the <kbd>I</kbd> key to get into `INSERT` mode.  
•	
![image](https://user-images.githubusercontent.com/66754143/234029761-96aedbd6-ed91-4e2e-916d-2479a26159f5.png)


•	Replace pick with reword on the commit you wish to amend.  
•	
![image](https://user-images.githubusercontent.com/66754143/234029784-b58b8644-0818-43f5-a924-198ee809a4d5.png)


•	Press the <kbd>esc</kbd> key to exit `INSERT` mode, type `:wq` and press the <kbd>return</kbd> key to save and exit the text editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/234029970-0e28b4c7-e677-4726-a930-eab7c4622dd9.png)


•	Press the <kbd>I</kbd> key to get into `INSERT` mode.  
•	
![image](https://user-images.githubusercontent.com/66754143/234030005-20c3dcf2-95b4-4e44-ad4a-232a14c3e373.png)


•	Amend the previous commit message.  
•	
![image](https://user-images.githubusercontent.com/66754143/234030018-333dd7ef-e689-4b68-a814-c2183e620c0c.png)


•	Press the <kbd>esc</kbd> key to exit `INSERT` mode, type `:wq` and press the <kbd>return</kbd> key to save and exit the text editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/234030040-ad2b7e50-87ad-4e9f-9d55-7234f5136d62.png)


•	Type `git log --oneline` and press the <kbd>return</kbd> key to get the commit log and you’ll see that the previous commit has been reworded.  
•	
![image](https://user-images.githubusercontent.com/66754143/234030056-6a32e44a-71fb-4856-8816-80b2160ec406.png)

