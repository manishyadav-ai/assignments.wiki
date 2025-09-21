**Problem Statement**

* 1. Pull Ubuntu container 
* 2. Run this container and map port 80 on the local 
* 3. Install Apache2 on this container 
* 4. Check if you are able to access the Apache page on your browser

**Solution**

* 1. Launch an EC2 instance
  * Go to AWS Management Console → EC2 → Launch Instance
  * Choose Amazon Linux 2 or Ubuntu AMI (t2.micro for testing is fine).
  * Allow SSH (port 22) and HTTP (port 80) in the Security Group.
  * Launch and connect using SSH:
  * ssh -i <your-key.pem> ubuntu@<public-ip>

* 2. Install Docker on EC2
  * sudo apt update -y
  * sudo apt install -y docker.io
  * sudo systemctl start docker
  * sudo systemctl enable docker
  * sudo usermod -aG docker ubuntu

* Logout & login again so ubuntu user can run docker.

* 3. Pull Ubuntu container
  * docker pull ubuntu:latest

* 4. Run the container & map port 80
  * docker run -it -d -p 80:80 --name apache-container ubuntu:latest
* This starts a container named apache-container and maps EC2:80 → Container:80.

* 5. Install Apache2 inside the container
* Enter the container:
  * docker exec -it apache-container bash

* Inside container:
  * apt update
  * apt install -y apache2
  * service apache2 start

* 6. Verify Apache is running
* Inside container:
  * ps aux | grep apache2

<img width="2255" height="1247" alt="image" src="https://github.com/user-attachments/assets/363ad62d-55af-4c08-bb34-bd35da406539" />
