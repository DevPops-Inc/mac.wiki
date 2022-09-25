•	The following resolution is how to resolve when your commit is declined due to GitHub email privacy restriction.  
•	
<img width="466" alt="image" src="https://user-images.githubusercontent.com/66754143/192154076-e8eda200-756f-4011-a37b-e79e41c4ddf3.png">


•	Go to your GitHub account in a web browser, expand the profile menu and select “Settings.”  
•	
<img width="512" alt="image" src="https://user-images.githubusercontent.com/66754143/192154082-4d8181e5-4ae3-40a2-80e4-1142b0c6e67f.png">


•	Select the “Emails” tab, scroll down to “Keep my addresses private” and click the checkbox.  Highlight the non-reply email and press the “command” and “C” keys to copy it.  
•	
<img width="516" alt="image" src="https://user-images.githubusercontent.com/66754143/192154092-8ffad18c-72c1-4635-bfab-eb8ae607573a.png">


•	Return to the Terminal, type `git config --global user.email “< non-reply email >”` and press the “return” key to configure Git to use your non-reply email for commits.  
•	
<img width="468" alt="image" src="https://user-images.githubusercontent.com/66754143/192154095-f856efaf-4c0f-4b25-9b1c-b821db2b3320.png">


•	Type `git reset --soft HEAD~1` and press the “return” key to reset settings.  
•	
<img width="358" alt="image" src="https://user-images.githubusercontent.com/66754143/192154100-5feac16b-fe23-4740-980d-5985ee353688.png">


•	Type `git commit -m “< commit message >”` and press the “return” key to commit your changes.  
•	
<img width="489" alt="image" src="https://user-images.githubusercontent.com/66754143/192154103-0f2c6329-5d97-414e-95c1-2b3df49f4853.png">


•	Type `git push` and press the “return” key to push your changes.  This time your changes will complete.  
•	
<img width="436" alt="image" src="https://user-images.githubusercontent.com/66754143/192154106-f71c1f63-5faf-409e-9f75-22dc4e1fecc2.png">


•	You can sanity check GitHub in the web browser to see the that latest commit happened.  
•	
<img width="513" alt="image" src="https://user-images.githubusercontent.com/66754143/192154109-d9ae9fb2-0a9e-426b-a365-f84e57c80f86.png">


