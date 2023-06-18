•	Type `aws iam list-users` and press the <kbd>return</kbd> key to list the users.  
•	
<img width="300" alt="image" src="https://github.com/VicPhanDevOps/mac/assets/66754143/96f3716d-fdc1-4914-8834-5378bcae6477">


•	Type `aws iam list-attached-user-policies --user-name < username >` and press the <kbd>return</kbd> key to list the attached policies for the user you wish to delete.  
•	
<img width="600" alt="image" src="https://github.com/VicPhanDevOps/mac/assets/66754143/960c6585-9728-4d02-8820-c22b3d8f7cd9">


•	Type `aws iam detach-user-policy --user-name < username > --policy-arn < ARN >` and press the <kbd>return</kbd> key to detach the policy from the user.  
•	
<img width="500" alt="image" src="https://github.com/VicPhanDevOps/mac/assets/66754143/75e7aff0-503b-4878-bebd-f438b630d470">


•	Type `aws iam delete-user --user-name < username >` and press the <kbd>return</kbd> key to delete the user.  
•	
<img width="400" alt="image" src="https://github.com/VicPhanDevOps/mac/assets/66754143/6f9e1bd5-dbc1-4fdf-9ae5-142ff645452a">


•	Type `aws iam list-users` and press the <kbd>return</kbd> key and the user will no longer be there.  
•	
<img width="300" alt="image" src="https://github.com/VicPhanDevOps/mac/assets/66754143/a009384a-c618-43d4-8fb2-eab09f1f72f8">
