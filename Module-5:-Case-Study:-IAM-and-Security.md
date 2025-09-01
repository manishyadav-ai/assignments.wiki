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

**Solution**:

* Create IAM Users and Assign to Groups
* Create these users:
  * Dev-Admin
  * Dev-User
  * Prod-Admin
  * Prod-User
  * Test-User

* And assign them to:
  * Developers group: Dev-Admin, Dev-User
  * Production group: Prod-Admin, Prod-User
  * Testers group: Test-User

* Create IAM Groups
  * Go to AWS Console → IAM → User groups
  * Click "Create group"
  * Enter group name (e.g., Developers)
  * (Optional) Attach policy for the group (can be done later)
  * Click "Create group"
  * Repeat for:
  * Production
  * Testers

* Create IAM Users
  * Go to IAM → Users → Click “Add users”
  * Enter user name (e.g., Dev-Admin)

* Select Access type:
  * AWS Management Console access (set password)
  * Uncheck "Programmatic access" for Admins
  * Check "Programmatic access" for non-admin users (Dev-User, Prod-User, Test-User)
  * Set custom password (require password reset if needed)
  * Add user to the relevant group:
  * Dev-Admin → Developers
  * Dev-User → Developers
  * Prod-Admin → Production
  * Prod-User → Production
  * Test-User → Testers

* Review and Create user
* Repeat for each user.

* Attach Permissions to Groups
  * Go to IAM → User groups
  * Click on a group (e.g., Developers)
  * Go to the Permissions tab → Click Attach policies
* Choose a policy like:
  * PowerUserAccess for Developers
  * AdministratorAccess for Production
  * AmazonEC2ReadOnlyAccess for Testers

* Click Attach policy

* Create Access Keys for Non-Admin Users
  * Only for: Dev-User, Prod-User, Test-User
  * Go to IAM → Users
  * Click on Dev-User
  * Go to Security credentials tab
  * Under Access keys, click “Create access key”
  * Download or securely save the key and secret
  * Repeat for other non-admin users.

* Create IAM Roles for EC2
* We’ll create:
  * EC2-S3-Access-Role (S3 read access)
  * EC2-SSM-Access-Role (for Session Manager)

* A. Create Role for EC2
  * Go to IAM → Roles → Click Create role
  * Trusted entity: Choose AWS service
  * Use case: Select EC2 → Click Next
  * Attach policies:
  * For S3 Role: AmazonS3ReadOnlyAccess
  * For SSM Role: AmazonSSMManagedInstanceCore
  * Click Next
  * Name:
  * For S3 role: EC2-S3-Access-Role
  * For SSM role: EC2-SSM-Access-Role
  * Click Create role

* B. Attach Role to EC2 Instance
  * Go to EC2 → Instances
  * Select the instance → Click Actions → Security → Modify IAM Role
  * Choose one of the roles (e.g., EC2-SSM-Access-Role)
  * Click Update IAM role

* Enable MFA for IAM Users
  * Go to IAM → Users
  * Select user (e.g., Dev-Admin)
  * Go to Security credentials tab
  * Under MFA device, click “Assign MFA device”
  * Choose Virtual MFA device → Click Next
  * Open Google Authenticator / Authy
  * Scan QR code
  * Enter two consecutive MFA codes → Click Assign MFA
  * Repeat for all users.

* You can also set a policy requiring MFA to access AWS.

* Create CloudWatch Alarm for EC2 Metrics
  * Example: Alarm when EC2 CPU > 80%
  * Go to CloudWatch → Alarms → Create Alarm
  * Select Metric:
  * Browse: EC2 → Per-Instance Metrics → CPUUtilization
  * Select your instance
  * Click Select metric
  * Set:
  * Statistic: Average
  * Period: 5 minutes
  * Threshold: Greater than 80
  * Evaluation: 2 of 2 periods
  * Click Next
  * Notification:
  * Create SNS topic or choose existing
  * Add admin email (confirm subscription)
  * Click Next → Name alarm: HighCPU-Prod
  * Click Create alarm

* Set Up AWS Organizations
  * Go to AWS Organizations service
  * Click Create organization
  * Choose: All features (recommended)
  * Once created, you'll have a management/root account
  * To add other AWS accounts:
  * Click Add account
  * Choose: Create new or Invite existing

* Optional Features:
  * Use Service Control Policies (SCP) to restrict actions
  * Centralized billing
  * Group accounts into OUs (Organizational Units) (e.g., Dev, Prod)

![image](https://github.com/user-attachments/assets/b66ba62f-f800-4dd1-ac1b-24602bb40a9d)

![image](https://github.com/user-attachments/assets/dd610f75-409d-4b8e-bbea-2ca7a159d862)

![image](https://github.com/user-attachments/assets/1ce4b6b4-c754-432c-8321-d3de95c35561)

![image](https://github.com/user-attachments/assets/472bd15f-982e-4fc2-9180-5ebb956127a5)

![image](https://github.com/user-attachments/assets/cc5c1c16-7d33-4309-b7e2-17025d6ead53)

![image](https://github.com/user-attachments/assets/2b0a5715-9d84-4d10-b138-4a5eebf3f33c)

![image](https://github.com/user-attachments/assets/26cc8a8a-3148-4545-9c4e-ef6cef6e8d35)

![image](https://github.com/user-attachments/assets/757bd7dd-04ff-4f59-92f7-ec821c5fd7a3)

![image](https://github.com/user-attachments/assets/f2cecdd6-9727-4fea-bf1b-69b7d61818b0)

