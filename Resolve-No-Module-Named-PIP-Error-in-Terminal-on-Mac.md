•	The following resolution is for if you receive no module named PIP error when running the `pip --version` command.  
•	
![image](https://user-images.githubusercontent.com/66754143/196057985-60d7ae5e-3c1f-40e3-a1a0-607a0ccb2b3c.png)


•	Type `pip3 --version` and press the “return” key to sanity check that PIP3 is installed.  
•	
![image](https://user-images.githubusercontent.com/66754143/196057990-722aa2bf-002b-4e39-a862-0110a51954a7.png)


•	If PIP3 is installed, then type `ln -s /usr/local/bin/pip3 /usr/local/bin/pip` and press the “return” key to create a symbolic link between PIP3 and PIP.  
•	
![image](https://user-images.githubusercontent.com/66754143/196057992-12cb4571-56ea-4a61-86f0-9135da4b12b9.png)


•	If there already is a symbolic link between PIP3 and PIP, then type `rm /usr/local/bin/pip` and press the “return” key to delete it.  
•	
![image](https://user-images.githubusercontent.com/66754143/196057995-f26ee276-2a37-492d-9fe5-acb9b30bd680.png)


•	Press the up arrow key twice to recall `ln -s /usr/local/bin/pip3 /usr/local/bin/pip` and press the “return” key to create a symbolic link between PIP3 and PIP.  
•	
![image](https://user-images.githubusercontent.com/66754143/196058001-4ff2376c-1615-4dca-9e94-efd0b15df51d.png)


•	Type `pip --version` and press the “return” key and it will give you the PIP version this time without the no module error.  
•	
![image](https://user-images.githubusercontent.com/66754143/196058007-5a757f68-8f10-48de-9336-1992af2874ae.png)

