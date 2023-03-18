•	Press the <kbd>command</kbd> key and spacebar to launch Spotlight Search, type “terminal” and select the “Terminal” application.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112243-7cf4d21c-de79-4a5a-864a-50d1700fa0cc.png)


•	Type `cd < location of Terraform files >`  and press the <kbd>return</kbd> key to change directory to the location of the Terraform files.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112246-48139fb1-bff9-4113-bff6-9084ab0d64ff.png)


•	Type `terraform init` and press the <kbd>return</kbd> key to initialize Terraform.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112250-13c181fd-ddda-485f-956d-a2563f318b2f.png)


•	Type `terraform apply` and press the <kbd>return</kbd> key to apply the configuration.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112256-ffa22bfa-0fbe-4bbb-8144-f254d889cd10.png)


•	Type `yes` and press the <kbd>return</kbd> key to confirm.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112262-4150d4a4-5db3-49bb-b2df-aa1b8d587cb4.png)


•	Type `touch outputs.tf` and press the <kbd>return</kbd> key to create the blank `outputs.tf` file.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112268-131d0b8d-7e50-4f75-b102-669be9e33322.png)


•	Type `open -a “Visual Studio Code.app” outputs.tf` and press the <kbd>return</kbd> key to launch the `outputs.tf` file in Visual Studio Code.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112278-df093055-adff-4b18-8cc3-77b76b9d9006.png)


•	Type `output “< output 1 >” {` and press the <kbd>return</kbd> key to define the output 1 block and open its scope.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112290-a14b603e-e188-4a1d-8c31-553f43cd4dd9.png)


•	Type `description < align equal sign > = “< description >”` and press the <kbd>return</kbd> key to set the description.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112295-1cb399cb-972a-4669-a1b0-e41bb4de7bcc.png)

•	Type `value < align equal sign > = < value >` and press the <kbd>return</kbd> key to set the value.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112313-1802bff8-8fe9-4d96-aa8a-a8ecfdd88547.png)


•	Press the <kbd>shift</kbd> and <kbd>tab</kbd> keys to decrease the indent, type `}` and press the <kbd>return</kbd> key twice to close scope of the `output “< output 1 >” {` block.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112320-7591405b-1d56-4d5e-aa56-984d424ebe6d.png)


•	Type `output “< output 2 >” {` and press the <kbd>return</kbd> key to define the output 2 block and open its scope.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112324-0fc62e4f-d591-47c2-aea2-588c5060cd7a.png)


•	Type `description < align equal sign > = “< description >”` and press the <kbd>return</kbd> key to set the description.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112329-1cbc2632-1b19-4bab-9cf4-2857c12950fd.png)


•	Type `value < align equal sign > = < value >` and press the <kbd>return</kbd> key to set the value.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112338-8308cb22-c8e8-4a3d-9cab-c33895271240.png)


•	Press the <kbd>shift</kbd> and <kbd>tab</kbd> keys to decrease the indent, type } and press the <kbd>return</kbd> key to close the scope of the `output “< output 2 >”` block.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112345-c5679052-fd3c-4e40-956a-4144dfc744d6.png)


•	Press the <kbd>command</kbd> and <kbd>S</kbd> keys to save the file.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112350-b0f80d50-03e4-4bca-9022-bfccd18d804c.png)


•	Type `terraform apply` and press the <kbd>return</kbd> key to apply configuration.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112360-0ebd2337-0cbe-49ce-ad73-edf97e53a96c.png)


•	Type `yes` and press the <kbd>return</kbd> key to confirm.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112364-c3e5c9c5-9e64-4992-b2c9-615fc70628f1.png)


•	Type `terraform output` and press the <kbd>return</kbd> key to get the outputs.  
•	
![image](https://user-images.githubusercontent.com/66754143/226112368-50d085a8-d769-439e-8bdb-c34eb902d98b.png)

