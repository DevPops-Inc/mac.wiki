•	Type `aws ec2 describe-instances --output table --query ‘Reservations[].Instances[].[Tags[?Key==’Name’] | [0].Value, State.Name]’` and press the <kbd>return</kbd> key to get the EC2 names table.  
•	 
![image](https://github.com/VicPhanDevOps/mac/assets/66754143/7f7adfd3-e4b2-427f-91d4-0030b7c69827)

