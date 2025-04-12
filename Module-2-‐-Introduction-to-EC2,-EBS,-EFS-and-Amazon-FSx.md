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

2. Create a 20 GB EBS Volume
* Go to EC2 → Elastic Block Store → Volumes
* Click Create Volume
* Size: 20 GiB
* Availability Zone: Same as your EC2 instance (e.g., us-east-1a)
* Volume Type: gp2
* Click Create Volume

3. Attach EBS Volume to EC2
* Select the newly created volume
* Click Actions → Attach Volume
* Choose your instance and device name (e.g., /dev/xvdf)
* Attach it

4. Connect to the EC2 Instance

5. Format and Mount the Volume
* Check if volume is attached
    lsblk
* Create file system
    sudo mkfs -t xfs /dev/xvdf
* Make mount directory
    sudo mkdir /data
* Mount the volume
    sudo mount /dev/xvdf /data

6. Resize the Volume (e.g., to 40 GB)
* Go to EC2 → Volumes → Select the 20GB volume
* Click Actions → Modify Volume
* Set Size to 40 GiB → Apply

7. Resize the Filesystem
* Check new size
  lsblk
* Resize the filesystem
    sudo xfs_growfs /data
* Verify
    df -h

![image](https://github.com/user-attachments/assets/61b22985-edf7-4861-9b82-6829babc0b60)

![image](https://github.com/user-attachments/assets/af4216a9-b82c-4d10-b111-e51fe1894d14)

![image](https://github.com/user-attachments/assets/5330deda-25a5-4dcf-b592-4c539520f302)

![image](https://github.com/user-attachments/assets/5cdf0ee5-69c7-4cb6-8f39-ea45710a5905)

![image](https://github.com/user-attachments/assets/35aa7c20-96c1-4428-be19-28fc3130eb2f)

# Assignment 3- EC2 and EFS 

_Tasks To Be Performed:_ 1. Create an EFS and connect it to 3 different EC2 instances. Make sure that all instances have different operating systems. For instance, Ubuntu, Red Hat Linux and Amazon Linux 2.

Solution: 

![image](https://github.com/user-attachments/assets/8176f261-1695-4805-a646-587ebddb106e)

1. Create EC2 Instances (Ubuntu, Red Hat, Amazon Linux 2)
* Go to EC2 → Launch Instance
* Launch three separate instances:
  Name: Ubuntu-EC2, RedHat-EC2, AmazonLinux2-EC2
* Choose respective AMIs:
  Ubuntu 20.04 LTS
  Red Hat Enterprise Linux 8
  Amazon Linux 2
* Use same VPC, Subnet, and ensure they are in the same Availability Zone
* Open ports: SSH (22), NFS (2049) in Security Group
* Assign Key Pair for SSH access
* Launch instances

2. Create Amazon EFS
* Go to EFS → Create File System
* Set name: Shared-EFS
* Choose the same VPC as the EC2s
* Set Availability Zones to match all 3 EC2 instances
* Use default performance mode and throughput
* Create the file system

3. Configure EFS Security Group
* Allow NFS (port 2049) inbound from the EC2 security group

4. Install NFS Utilities on Each EC2 Instance

5. Mount the EFS on Each Instance
* Create a directory to mount:
  sudo mkdir /mnt/efs
* Mount the file system:
  sudo mount -t nfs4 -o nfsvers=4.1 <EFS-DNS>:/ /mnt/efs
  (Replace <EFS-DNS> with the EFS mount target's DNS name, e.g., fs-1234.efs.us-east-1.amazonaws.com)
* To make the mount persistent:
  echo "<EFS-DNS>:/ /mnt/efs nfs4 defaults,_netdev 0 0" | sudo tee -a /etc/fstab

6. Test Shared Access
* Create a file from one instance:
  echo "Hello from Ubuntu" | sudo tee /mnt/efs/hello.txt
* Check it from the other two EC2s:
  cat /mnt/efs/hello.txt


![image](https://github.com/user-attachments/assets/ba8d0959-9e69-4a44-897c-63e071ca786c)

![image](https://github.com/user-attachments/assets/9423f860-7a53-4133-99e6-54c2fba671f8)

![image](https://github.com/user-attachments/assets/19385e8a-66eb-4332-902a-c5fbba741fe9)

![image](https://github.com/user-attachments/assets/937c0c41-775f-446f-ba59-02a79cd82bd2)

![image](https://github.com/user-attachments/assets/6ffccd5b-6775-4ccd-a74d-d949e5249c4c)

![image](https://github.com/user-attachments/assets/354297cc-5439-4c7e-848b-875289657afb)

# Assignment 4- FSx

Problem Statement: You work for XYZ Corporation and the current requirement in the organization is for faster file sharing, which can also help in data replication from on-premises infrastructure. 
Tasks To Be Performed: 1. Create an FSx file system for a Windows file server: a. Make sure you have AWS Managed Active Directory with a valid domain name b. Connect it to your Windows EC2 server 2. Create an FSx file system for Lustre and attach it to an Amazon Linux 2 instance

Solution

![image](https://github.com/user-attachments/assets/fbdd77b0-7299-4134-bb6e-e68c6913d779)

🔹 1. Create AWS Managed Microsoft AD
(Required for FSx for Windows to work)
Go to AWS Directory Service → Create directory
Choose AWS Managed Microsoft AD
Fill:
Directory DNS name: corp.local
NetBIOS name: CORP
VPC and Subnets: Choose the same as your EC2
Wait until status is Active

🔹 2. Create FSx for Windows File Server
Go to Amazon FSx → Create File System
Choose FSx for Windows File Server
Configuration:
Storage Capacity: 32 GB+ (based on need)
Throughput capacity: Default or increase as needed
Select the AWS Managed AD you created
Select same VPC & Subnets as EC2
Create the FSx

🔹 3. Launch a Windows EC2 Instance
Use Windows Server 2025 AMI
Ensure it's in the same VPC & subnet as FSx
Use an instance profile with permission to join domain (optional)
After launch, RDP into the instance
Join domain:

🔹 4. Connect Windows EC2 to FSx
After domain join:
Get the DNS name of FSx from FSx dashboard
Open File Explorer > \\<fsx-dns-name>\share
You can map it as a network drive (e.g., Z:\)

🔹 5. Create FSx for Lustre
Go to Amazon FSx → Create File System
Select FSx for Lustre
Storage capacity: Choose your size
Link to S3 bucket (optional) if needed
Choose VPC, subnet matching Linux EC2

🔹 6. Launch Amazon Linux 2 EC2
Use Amazon Linux 2 AMI
Ensure it’s in same subnet/VPC as FSx Lustre
Install Lustre client:
sudo yum install -y lustre-client
sudo mkdir /mnt/fsx
sudo mount -t lustre fs-xxxxxxxx.fsx.<region>.amazonaws.com@tcp:/fsx /mnt/fsx


![image](https://github.com/user-attachments/assets/03e4caea-f78f-4c54-9b6d-d76bf9d1a593)

![image](https://github.com/user-attachments/assets/853aeb67-c448-4c64-be24-b7baf37bc795)

![image](https://github.com/user-attachments/assets/135d9be0-be48-4bee-a4bc-2f118c235bf3)

