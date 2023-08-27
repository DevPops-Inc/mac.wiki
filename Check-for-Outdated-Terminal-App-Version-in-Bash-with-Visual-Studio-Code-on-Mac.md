•	Press the <kbd>command</kbd> key and spacebar to launch Spotlight Search, type “terminal” and select the “Terminal” application.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/5949bd40-c238-435a-93cf-512fb819f4d4)


•	Type `cd < directory >` and press the <kbd>return</kbd> key to change directory to where you’d like to save the Bash script for checking an outdated Terminal app.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/32abe476-def6-43b6-ae48-c2124cf44211)


•	Type `code < script name >.sh` and press the press the <kbd>return</kbd> key to create the Bash script in Visual Studio Code.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/1c4d6764-5937-48ee-8dfa-123fb163033d)


•	The blank script will open in Visual Studio Code.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/c2e7b66e-4af6-4847-ae69-025d51b75476)


•	Type `#!/bin/bash` and press the <kbd>return</kbd> key twice to set the shebang.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/2a9fb1a6-6472-4145-b852-eb9a498efaac)


•	Type `# < comment >` and press the <kbd>return</kbd> key twice to comment that this script is for checking a Terminal app version.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/a8b65c38-c071-4ff8-a6a8-024dd379c91b)


•	Type `< variable >=$(< get app version command >)` and press the <kbd>return</kbd> key twice to declare a variable that captures the results of getting the app version.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/a7698a76-5642-48a4-829a-045f626440ea)


•	Type `if [[ $< variable > == “< outdated app version >.”* ]];` then and press the <kbd>return</kbd> key to check for the outdated version of the app.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/b7075728-3d82-494b-a647-1058ddfdb8af)


•	Press the <kbd>tab</kbd> key to indent, type the command(s) if the app is outdated (I update the app in my example) and press the <kbd>return</kbd> key to set the action(s) if the app is outdated.  
•	![image](https://github.com/VicPhanDevOps/mac/assets/66754143/d64ba476-30a7-4a6a-a546-de5e2363f4d5)

•	Press the <kbd>shift</kbd> and <kbd>tab</kbd> keys to decrease indent, type else and press the <kbd>return</kbd> key to define the else statement.  
•	![image](https://github.com/VicPhanDevOps/mac/assets/66754143/dff92dd3-4c26-49f3-8a8e-cf203da7fc69)

•	Press the <kbd>tab</kbd> key to indent, type command(s) if the app is up-to-update (I print the app version in my example) and press the <kbd>return</kbd> key to set the action(s) if the app is current.  
•	![image](https://github.com/VicPhanDevOps/mac/assets/66754143/e13dc536-05ff-4aa8-9045-657d8b605ad9)

•	Press the <kbd>shift</kbd> and <kbd>tab</kbd> keys to decrease indent, type `fi` and press the <kbd>return</kbd> key to close the scope of the if statement.  
•	![image](https://github.com/VicPhanDevOps/mac/assets/66754143/49a478e0-32ca-43b9-bcf7-54b8491695ce)

•	Press the <kbd>command</kbd> and <kbd>S</kbd> keys to save.  
•	![image](https://github.com/VicPhanDevOps/mac/assets/66754143/2fd9318f-dfdf-4fac-aa3f-4a63cc57b151)

•	Return to the Terminal, type `chmod +x < script name >.sh` and press the <kbd>return</kbd> key to grant the script execution permission.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/e2a05337-02e2-4048-9f11-03b2753d4fc8)

•	Type `./< script name >.sh` and press the <kbd>return</kbd> key to run the script.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/3a003b59-51b8-4e5c-a412-df359844cb95)

