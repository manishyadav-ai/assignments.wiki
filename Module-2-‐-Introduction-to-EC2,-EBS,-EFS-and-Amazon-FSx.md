**Assignments 1- EC2**

_Problem Statement:_ You work for XYZ Corporation. Your corporation wants to launch a new web-based application using AWS Virtual Machines. Configure the resources accordingly for the tasks. 

_Tasks To Be Performed:_ 1. Create an instance in the US-East-1 (N. Virginia) region with an Ubuntu OS and install Nginx for making them web servers. 
2. Change the default website with a page displaying the message: “Hello World”

**Solution**
1.	Create EC2 instance with public ip and 80 port enabled
2.	update packages: sudo apt update -y
3.	install webserver: sudo apt install nginx -y
4.	move to folder: cd /var/www/html
5.	check the file: ls
6.	create a file: nano index.html
7.	to see the file content: cat index.html


![image](https://github.com/user-attachments/assets/61b22985-edf7-4861-9b82-6829babc0b60)
