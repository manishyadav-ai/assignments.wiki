# **Assignments 1- EC2**

_Problem Statement:_ You work for XYZ Corporation. Your corporation wants to launch a new web-based application using AWS Virtual Machines. Configure the resources accordingly for the tasks. 

_Tasks To Be Performed:_ 1. Create an instance in the US-East-1 (N. Virginia) region with an Ubuntu OS and install Nginx for making them web servers. 
2. Change the default website with a page displaying the message: “Hello World”

**Solution**

![image](https://github.com/user-attachments/assets/631ac7ec-f7c3-47ac-8dd5-1e656301f954)

1. Login to AWS Console
* Go to https://console.aws.amazon.com/
* Switch to region: US East (N. Virginia) (us-east-1)

2. Launch EC2 Instance
* Go to EC2 Dashboard → “Launch Instance”
* Name: WebServer-1
* AMI: Ubuntu Server 20.04 LTS (Free Tier Eligible)
* Instance Type: t2.micro (Free Tier)
* Key Pair: Create new or use existing key for SSH access
* Network Settings:
* Allow SSH (port 22) and HTTP (port 80) in the Security Group
* Storage: Default 8GB gp2 (or adjust as needed)
* Launch the instance

3. Connect to the EC2 Instance

4. Install NGINX Web Server
* sudo apt update
* sudo apt install nginx -y
* verify 
* sudo systemctl status nginx

5. Replace Default Web Page
* echo "Hello World" | sudo tee /var/www/html/index.html

6. Test the Setup
* Open your browser
* Visit: http://<Public-IP>
* You should see: Hello World

![image](https://github.com/user-attachments/assets/61b22985-edf7-4861-9b82-6829babc0b60)

![image](https://github.com/user-attachments/assets/f1c15b02-1977-4ada-bf8a-2869b2ed767b)

![image](https://github.com/user-attachments/assets/c4e7de13-01d1-4fdf-b993-1d51460dd9c0)


# Assignments 2- EBS

_Problem Statement:_ You work for XYZ Corporation. Your corporation wants to launch a new web-based application using AWS Virtual Machines. Configure the resources accordingly with appropriate storage for the tasks. 

_Tasks To Be Performed:_ 1. Launch a Linux EC2 instance. 2. Create an EBS volume with 20 GB of storage and attach it to the created EC2 instance. 3. Resize the attached volume and make sure it reflects in the connected instance

_Solution_

![image](https://github.com/user-attachments/assets/d5c52385-97d0-49e0-883e-54f3cf6cc791)

1. Launch a Linux EC2 Instance
* Go to AWS Console → EC2 → Launch Instance
* Name: Linux-Web-Instance
* AMI: Amazon Linux 2 (or Ubuntu if preferred)
* Instance Type: t2.micro
* Key Pair: Create or choose an existing key
* Network Settings:
* Allow SSH (Port 22), HTTP (Port 80)
* Storage: Default Root Volume (8GB gp2)
* Launch the instance

