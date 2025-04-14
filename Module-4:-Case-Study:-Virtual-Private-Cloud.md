**Problem Statement**: You are a cloud architect tasked with designing a secure and efficient Virtual Private Cloud (VPC) for a rapidly growing e-commerce platform. The platform currently operates in a single region but plans to expand to multiple regions in the future to improve availability and reduce latency for global customers. Keeping in mind the complexity and security of the architecture. 

**Objective**: Design multiple VPC architectures that ensure high availability, scalability, and security for the e-commerce platform. The design should support future expansion to multiple regions while maintaining optimal performance for customers. 

**Requirements**: 
1. VPC Design: 
   * Create 3 VPCs, Prod-Net (N. Virgina), Dev-Net (N. Virgina) and Test-Net (Oregon) with CIDR block 10.10.0.0/16, 11.11.0.0/16 and 20.20.0.0/16 
     respectively. 
   * Divide the VPC Prod-Net into 2 public and 3 private subnets to separate the web application, database servers, and other services. 
   * Divide Dev-Net and Test-Net in one of each public and private subnets. 

2. Subnets and Routes: 
   * Create subnets in each Availability Zone (AZ) for high availability and fault tolerance in each of the VPCs. 
   * Configure route tables of public subnets in each VPC to direct traffic between subnets and to the internet gateway for outbound internet access. 
   * Create a separate route table to direct traffic to private subnets using ANT gateways. Make sure one private subnet is not attached to the Internet 
     or NAT gateway in each VPC.

3. VPC Peering: 
   * Set up VPC peering connections between the Dev-Net VPC and Test-Net VPC in different regions for inter-region communication

4. Transit Gateways: 
   * Consider using Transit Gateway to simplify the management of Dev-Net and Prod-Net VPCs. 

5. Endpoints: 
   * Configure VPC endpoints for S3 to allow private access to this service without going over the internet.

**Solution**

<img src="https://github.com/user-attachments/assets/d32a998f-adff-4a78-bf12-5db1f8cdea5d" width="300"/>

1. VPC Design

<img src="https://github.com/user-attachments/assets/23f49c44-70ef-4269-8e6d-5f87d5187a9f" width="300"/>

2. Subnets and Route Tables
    * Internet Access
    * Attach an Internet Gateway (IGW) to each VPC.
    * Create public route tables:
     * Associate with public subnets.
     * Routes:
       * 0.0.0.0/0 → IGW
   * Private Subnets
    * Create a NAT Gateway in each public subnet (Prod and Dev only).
    * Associate private subnets with a custom route table:
     * Routes:
      * 0.0.0.0/0 → NAT Gateway
    * For one private subnet in each VPC:
     * Do not associate any route to the internet/NAT (for isolated services like DB).

3. VPC Peering (Dev-Net ↔ Test-Net)
   * Create inter-region VPC peering.
   * Update route tables in both VPCs:
     * Dev-Net Route Table: 20.20.0.0/16 → peering connection
     * Test-Net Route Table: 11.11.0.0/16 → peering connection
   * Update security groups to allow traffic from peer VPC CIDRs.

4. Transit Gateway (TGW for Prod-Net ↔ Dev-Net)
   * Create a Transit Gateway in N. Virginia.
   * Attach both Prod-Net and Dev-Net.
   * Update route tables:
     * Prod → 11.11.0.0/16 via TGW
     * Dev → 10.10.0.0/16 via TGW
   * Allow in security groups accordingly.

5. VPC Endpoints for S3
   * In each VPC:
   * Create a Gateway Endpoint for S3.
   * Attach to route tables of:
     * Private subnets (so they don’t go through NAT).
   * Route:
     * pl-68a54001 (S3 prefix list) → S3 endpoint