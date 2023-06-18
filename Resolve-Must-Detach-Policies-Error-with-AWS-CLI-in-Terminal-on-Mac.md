•	The following resolution is for if you receive an error saying you must detach all policies before deleting a user.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/241dca97-609c-4822-b7af-87e03a1eb889)


•	Type `aws iam list-attached-user-policies --user-name < username >` and press the <kbd>return</kbd> key to list the attached policies for the user.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/443687d0-de10-42f7-8ec9-3514fcc29671)


•	Type `aws iam detach-user-policy --user-name < username > --policy-arn < ARN >` and press the <kbd>return</kbd> key to detach the policy from the user.  
•	
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/9b379408-a47f-4188-9651-d5514b36f4cd)


