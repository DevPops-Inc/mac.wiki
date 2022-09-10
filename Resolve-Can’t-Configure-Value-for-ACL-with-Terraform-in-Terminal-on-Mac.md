•	The follow resolution is for if you an error saying you can’t configure a value for ACL.  
•	
<img width="403" alt="image" src="https://user-images.githubusercontent.com/66754143/189492335-83598180-34bd-44ec-90fb-8abb9b705f2c.png">


•	Type `vim < Terraform file >.tf` and press “return” key to create Terraform file in Vim text editor.  
•	
<img width="221" alt="image" src="https://user-images.githubusercontent.com/66754143/189492337-5610f6d9-4cff-42bd-bcf1-0d54ae93aa8d.png">


•	Press “I” key to get into insert mode, type `terraform {` and press “return” key to define terraform settings and open the scope.  
•	
<img width="75" alt="image" src="https://user-images.githubusercontent.com/66754143/189492347-faabdfa1-c21f-4369-a30f-b221ae0542b8.png">


•	Press spacebar twice to increase indent, type `required_providers {` and press “return” key to define `required_providers` settings and open the scope.  
•	
<img width="140" alt="image" src="https://user-images.githubusercontent.com/66754143/189492355-8bea7b27-cd4b-4c26-86fb-0ce85ff267e1.png">


•	Press spacebar four times to increase indent, type `aws = {` and press “return” key to define `aws` settings and open the scope.  
•	
<img width="140" alt="image" src="https://user-images.githubusercontent.com/66754143/189492361-53d4f2e1-8121-4525-8d42-4788b26b8220.png">


•	Press spacebar six times to increase indent, type source < align equal sign > = “hashicorp/aws” and press “return” key to set the source to hashicorp/aws.  
•	
<img width="192" alt="image" src="https://user-images.githubusercontent.com/66754143/189492377-3df24606-68e5-4ffe-9a11-08975b925900.png">


•	Press spacebar six times to increase indent, type `version < align equal sign > = “~> 3.74.2”` and press “return” key to set the version to roughly 3.74.2.  
•	
<img width="193" alt="image" src="https://user-images.githubusercontent.com/66754143/189492364-fc7a3749-4582-41b7-9075-dc4ec92a7019.png">


•	Press spacebar four times to increase indent, type `}` and press “return” key to close the scope for `aws` settings.  
•	
<img width="192" alt="image" src="https://user-images.githubusercontent.com/66754143/189492370-7b95124b-b585-461f-9be7-98f4e9c73958.png">


•	Press spacebar four times to increase indent, type `consul = {` and press “return” key to define `consul` settings and open the scope.  
•	
<img width="192" alt="image" src="https://user-images.githubusercontent.com/66754143/189492384-f3675c09-1dc9-401c-bcd7-f22904edd2e8.png">


•	Press spacebar six times to increase indent, type `source = “hashicorp/consul”` and press “return” key to set the source to `hashicorp/consul`.  
•	
<img width="205" alt="image" src="https://user-images.githubusercontent.com/66754143/189492390-49abec75-ea50-49d0-95ef-b28125e0d63d.png">


•	Press spacebar four times to increase indent, type `}` and press “return” key to close the scope for `consul` settings.  
•	
<img width="205" alt="image" src="https://user-images.githubusercontent.com/66754143/189492392-a127d753-e4ce-4e04-9f9e-2d41a8e2fff0.png">


•	Press spacebar twice to increase indent, type `}` and press “return” key to close the scope for `required_providers` settings.  
•	
<img width="205" alt="image" src="https://user-images.githubusercontent.com/66754143/189492398-846b1297-0de7-44f5-9122-b42455408d17.png">


•	Press spacebar twice to increase indent, type `required_version = “>= 0.13”` to set required version to greater than or equal to 0.13.  
•	
<img width="205" alt="image" src="https://user-images.githubusercontent.com/66754143/189492403-63b4afe0-7e8c-4573-83be-0199719aca9b.png">


•	Type `}` and press “return” key twice to close scope for terraform settings.  
•	
<img width="205" alt="image" src="https://user-images.githubusercontent.com/66754143/189492406-1a1ed028-51bc-4938-92ff-dc8fd6952321.png">


•	Press “Esc” key to get out of insert mode, type `:wq` and press “return” key to save and exit the text editor.  
•	
<img width="514" alt="image" src="https://user-images.githubusercontent.com/66754143/189492413-7c836f97-c914-4527-8599-0722a3216082.png">


•	Type `terraform init -upgrade` and press “return” key to initialize Terraform.  
•	
<img width="514" alt="image" src="https://user-images.githubusercontent.com/66754143/189492415-b714f52b-8d50-4ac8-8172-17da27ea3526.png">


•	Type `terraform apply` and press “return” key to apply configuration without receiving the error this time.  
•	
<img width="516" alt="image" src="https://user-images.githubusercontent.com/66754143/189492422-b0f3934d-5ac0-4cf0-bd0c-74936013606b.png">


•	Type `yes` and press “return” key to confirm.  
•	
<img width="403" alt="image" src="https://user-images.githubusercontent.com/66754143/189492424-c60834df-fdfb-4af9-900c-faa320442612.png">


•	Type `terraform show` and press “return” key to see the resources.  
•	
<img width="402" alt="image" src="https://user-images.githubusercontent.com/66754143/189492428-fb6836a7-023e-4fb1-b736-a49b6d5a9e03.png">

