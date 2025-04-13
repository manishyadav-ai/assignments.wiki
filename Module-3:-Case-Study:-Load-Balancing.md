**Problem Statement**: You are a cloud architect for a company planning to deploy a web application on AWS. The company's web application has gained popularity, and it now needs to ensure that it can handle increased traffic and provide high availability and fault tolerance.

**Objective**: Design an elastic, robust AWS architecture to support high traffic, ensuring high availability and fault tolerance for a growing web application.

**Requirements**: 
1. Elastic Load Balancing (ELB): 
   * Create an Application Load Balancer (ALB) to distribute incoming traffic across multiple EC2 instances hosting the web server. 
   * Create 3 target groups Green, Blue and Red hosting unique web pages. 
   * Configure the ALB with health checks to ensure that traffic is only routed to healthy instances. 
   * Enable path based routing for all target groups added as listeners. 
2. Amazon EC2 Auto Scaling: 
   * Create an Auto Scaling group for the web server EC2 instances. 
   * Define scaling policy based on CPU utilization metric to automatically add or remove instances based on demand.
   * Ensure that the Auto Scaling group spans multiple Availability Zones for high availability. 
3. Amazon Route 53: 
   * Register a domain name for the web application using Amazon Route 53. 
   * Configure DNS settings to route traffic to the Application Load Balancer.

**Solution**

<img src="https://github.com/user-attachments/assets/839bf288-da85-4047-80cf-0bae50eaab00" width="300"/>

1. Create Application Load Balancer (ALB)
   * a. VPC & Subnets
     * Ensure you have a VPC and at least 2 subnets in different Availability Zones.
   * b. Create Target Groups
     * Green Target Group: Instances hosting green.html
     * Blue Target Group: Instances hosting blue.html
     * Red Target Group: Instances hosting red.html
     * Target type: Instance
     * Protocol: HTTP, Port: 80
     * Health check path: /green.html, /blue.html, /red.html respectively
   * c. Create the ALB
     * Type: Internet-facing
     * Scheme: IPv4
     * Select the same VPC and subnets as your EC2 instances
     * Enable security group allowing HTTP (port 80)
   * d. Configure Listener Rules
     * Default Listener: HTTP:80
     * Add path-based routing rules:
     * /green.html → Green Target Group
     * /blue.html → Blue Target Group
     * /red.html → Red Target Group

2. Launch EC2 Instances for Each Target Group
   * Launch at least one EC2 in each group (Green, Blue, Red)
   * Install a web server (Apache or Nginx)
   * Upload a custom HTML page for each group:
>      echo "<h1>This is GREEN server</h1>" > /var/www/html/green.html
>      echo "<h1>This is BLUE server</h1>" > /var/www/html/blue.html
>      echo "<h1>This is RED server</h1>" > /var/www/html/red.html
   * Register instances in their respective Target Groups

3. Configure Auto Scaling
   * a. Launch Template / Configuration
     * AMI: Use an AMI with your web server and content
     * Instance Type: t2.micro (or as per need)
     * Key Pair: Enable SSH
     * Security Group: Allow HTTP (port 80)
   * b. Auto Scaling Group
     * Minimum: 2, Maximum: 6
     * Subnets: At least two across AZs
     * Attach to ALB Target Group
     * Scaling Policy:
     * Metric: CPU Utilization
     * Target Threshold: e.g., Add instance at > 70%, remove at < 30%

4. Setup Route 53
   * a. Register a Domain
     * From Route 53, register a domain (e.g., exampleapp.com)
   * b. Create Hosted Zone
     * Auto-created when domain is registered
   * c. Create Record Set
     * Type: A (Alias)
     * Alias Target: Select your ALB DNS name

![image](https://github.com/user-attachments/assets/3ff575d1-1aea-48e2-ada0-c29fe18e5c88)

![image](https://github.com/user-attachments/assets/108e7e8a-83da-4320-b418-2ba29e88dbdf)

![image](https://github.com/user-attachments/assets/a998c6d3-ba28-475e-bde1-a56379587ad8)

![image](https://github.com/user-attachments/assets/42d18f76-7e76-4583-a6d9-e2108b18cde1)

![image](https://github.com/user-attachments/assets/71eafb0e-3872-42ed-b386-58c1facef26e)

![image](https://github.com/user-attachments/assets/6006ab28-01b3-46fc-a962-13b98ef079e6)




