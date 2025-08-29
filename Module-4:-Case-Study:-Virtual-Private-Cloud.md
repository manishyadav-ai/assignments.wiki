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


<img width="2255" height="454" alt="image" src="https://github.com/user-attachments/assets/2fd14077-f5ff-4dc8-9fa2-9248e632cace" />

<img width="2232" height="765" alt="image" src="https://github.com/user-attachments/assets/d059dbe4-9a6a-4216-a6c8-b3429a6d4fc5" />

<img width="2244" height="867" alt="image" src="https://github.com/user-attachments/assets/926eab7e-1087-4988-bb9a-806621ff1add" />

<img width="2233" height="449" alt="image" src="https://github.com/user-attachments/assets/3b1abc09-14c8-4ff9-9dc8-a22da6398719" />

<img width="2255" height="462" alt="image" src="https://github.com/user-attachments/assets/3f2e7c09-e58c-4f65-8056-dd6e06899d5f" />

<img width="2254" height="451" alt="image" src="https://github.com/user-attachments/assets/9172755e-cbbb-4340-bb39-f18d7db7ea70" />

<img width="2254" height="405" alt="image" src="https://github.com/user-attachments/assets/c9a096c4-b367-4021-b283-b5609df9e2d8" />

<img width="2248" height="646" alt="image" src="https://github.com/user-attachments/assets/5ebdcffc-6a36-48be-a403-39d62ff9ac09" />

<img width="2255" height="462" alt="image" src="https://github.com/user-attachments/assets/2f657d11-9bd1-4b38-acb5-1129909e77ab" />

<img width="2255" height="454" alt="image" src="https://github.com/user-attachments/assets/3f79aa40-3f90-410c-a034-928755bf0b2c" />

<img width="2213" height="494" alt="image" src="https://github.com/user-attachments/assets/c3a95090-a6f0-4cac-99f7-c2b592b14888" />

<img width="2235" height="587" alt="image" src="https://github.com/user-attachments/assets/a3232fe1-7552-4c4b-9f4a-a0ddfbb25ec4" />

<img width="2240" height="396" alt="image" src="https://github.com/user-attachments/assets/77d92e78-dd3d-4df2-abbe-cb12118b2924" />

<img width="2239" height="401" alt="image" src="https://github.com/user-attachments/assets/2b03c3a2-3f9d-4123-bb43-250db1967132" />

<img width="2244" height="385" alt="image" src="https://github.com/user-attachments/assets/5ccb7fae-11f5-46b1-8fdc-c6b1f3d04ce2" />

