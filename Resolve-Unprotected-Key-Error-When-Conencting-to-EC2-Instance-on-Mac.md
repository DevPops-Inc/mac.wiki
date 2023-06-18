•	The following resolution is for when you receive the WARNING: `UNPROTECTED PRIVATE KEY FILE!` error when trying to connect via SSH to an EC2 instance.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/1c3edeef-6474-48f7-b20c-b820dac2f2cb)


•	Type `chmod 400 *pem` and press the <kbd>return</kbd> key to enabled permissions for the `.pem` files.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/15a7efc2-3481-486c-b3a4-8060fba70c9c)


•	Type `ssh -i “< .pem file >” < user >@< EC2 instance >`  and press the <kbd>return</kbd> key to connect to the instance via SSH.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/6078c980-37f1-44e3-96da-0c5932dc9081)


•	Type `yes` and press <kbd>return</kbd> key.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/dc633c7f-e5de-4531-b658-6dd4e9fd2e59)


•	You will connect to your EC2 instance with the error this time around where you can run commands.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/97e97fa4-481c-46b6-80c1-5f25ea765865)


•	Type `exit` and press the <kbd>return</kbd> key when you are ready to disconnect from the instance and return to the Mac’s shell.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/36815a3b-adfa-4502-8420-a4bbd48299b7)
