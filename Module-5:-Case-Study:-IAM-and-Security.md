**Problem Statement**: You are an AWS Solutions Architect tasked with setting up secure IAM practices for a new company that is migrating its infrastructure to AWS. The company operates in a highly regulated industry and requires strict controls over user access, encryption, and monitoring. 

**Objective**: Design and implement an IAM strategy that ensures secure access to AWS resources, implements multi-factor authentication (MFA), and enables monitoring and alerting through CloudWatch. 

**Requirements**: 
1. Create IAM Users with Permissions: 
   * Create 5 IAM users for each employee with the appropriate permissions based on their role. Name the users Dev-Admin, Dev-User, Prod-Admin, Prod-User 
     and Test-User 

2. Create IAM User Groups: 
   * Create 3 IAM user groups based on functional roles (e.g., Developers, Production, Testers). 
   * Assign users to groups to simplify permission management. 

3. Access Keys and IAM Roles: 
   * Create access keys for all Non-Admin users to provide programmatic access to AWS resources. 
   * Use 2 IAM roles for EC2 instances to securely access other AWS services without using access keys. 

4. Setup Multi-Factor Authentication (MFA): 
   * Enable MFA for all IAM users to add an extra layer of security. 

5. Configure a CloudWatch Alarm: 
   * Create CloudWatch alarms to monitor specific metrics (e.g., CPU utilization, network traffic) for abnormal behavior. 
   * Set up notifications to alert administrators when an alarm is triggered. 

6. Creating and Managing AWS Organizations: 
   * Create an AWS Organization to centrally manage billing, control access, and apply policies across multiple AWS accounts. 


![image](https://github.com/user-attachments/assets/757bd7dd-04ff-4f59-92f7-ec821c5fd7a3)

![image](https://github.com/user-attachments/assets/f2cecdd6-9727-4fea-bf1b-69b7d61818b0)

