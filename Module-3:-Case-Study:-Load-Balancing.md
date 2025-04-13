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

![image](https://github.com/user-attachments/assets/839bf288-da85-4047-80cf-0bae50eaab00)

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


