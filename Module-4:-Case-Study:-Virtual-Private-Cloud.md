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

1. Create the VPCs
   * Go to VPC → Your VPCs → Create VPC
   * Prod-Net (N. Virginia / us-east-1)
     * Name: Prod-Net
     * IPv4 CIDR: 10.10.0.0/16
   * Dev-Net (N. Virginia / us-east-1)
     * Name: Dev-Net
     * IPv4 CIDR: 10.11.0.0/16
   * Test-Net (Oregon / us-west-2)
     * Name: Test-Net
     * IPv4 CIDR: 10.20.0.0/16

✅ Validation: If you try to enter 11.11.0.0/16 or 20.20.0.0/16 (non-RFC1918), AWS will block creation.

2. Create Subnets
   * Prod-Net (5 subnets)
     * Public-A → 10.10.0.0/20 (AZ us-east-1a)
     * Public-B → 10.10.16.0/20 (AZ us-east-1b)
     * Private-App-A → 10.10.32.0/20 (AZ us-east-1a)
     * Private-App-B → 10.10.48.0/20 (AZ us-east-1b)
     * Private-DB-ISO → 10.10.64.0/20 (AZ us-east-1c)

   * Dev-Net (2 subnets)
     * Public → 10.11.0.0/20 (AZ us-east-1a)
     * Private-ISO → 10.11.16.0/20 (AZ us-east-1b)

   * Test-Net (2 subnets)
     * Public → 10.20.0.0/20 (AZ us-west-2a)
     * Private-ISO → 10.20.16.0/20 (AZ us-west-2b)

✅ Validation: Under VPC → Subnets, check that each VPC has ≥2 AZs covered.

3. Attach Internet Gateways
   * For each VPC:
     * VPC → Internet Gateways → Create IGW
     * Attach to Prod, Dev, Test VPCs.

4. Create NAT Gateways (Prod only)
   * In Prod-Net public subnets (A & B):
     * VPC → NAT Gateways → Create
     * Select subnet (Public-A or Public-B)
     * Allocate an Elastic IP.

✅ Validation: Two NAT GWs show as Available in different AZs.

5. Configure Route Tables
   * Prod
     * Public-RT (associate with Public-A/B)
     * Route: 0.0.0.0/0 → IGW
     * Private-App-RT-A (associate with Private-App-A)
     * Route: 0.0.0.0/0 → NAT-GW-A
     * Private-App-RT-B (associate with Private-App-B)
     * Route: 0.0.0.0/0 → NAT-GW-B
     * Private-DB-ISO-RT (associate with Private-DB-ISO)
     * No 0.0.0.0/0 route (keep isolated)

   * Dev
     * Public-RT (associate with Public)
     * Route: 0.0.0.0/0 → IGW
     * Private-ISO-RT (associate with Private-ISO)
     * Local routes only (will add peering to Test later)

   * Test
     * Public-RT (associate with Public)
     * Route: 0.0.0.0/0 → IGW
     * Private-ISO-RT (associate with Private-ISO)
     * Local routes only (will add peering to Dev later)

6. Create VPC Peering (Dev ↔ Test)
   * In Dev VPC (us-east-1):
   * VPC → Peering Connections → Create
     * Requestor: Dev-Net
     * Accepter: Test-Net (us-west-2)
     * Switch to Oregon (us-west-2) and accept request.
     * Update route tables:
   * In Dev Private-ISO-RT: 10.20.0.0/16 → pcx-dev-test
   * In Test Private-ISO-RT: 10.11.0.0/16 → pcx-test-dev

✅ Validation: In Peering Connections, state = Active.

7. Create S3 VPC Endpoints
   * For each VPC:
   * VPC → Endpoints → Create Endpoint
     * Service: com.amazonaws.<region>.s3 (Gateway type)
     * Attach to private route tables (Prod private-app, Prod private-DB, Dev/Test private-ISO).

✅ Validation: Route pl-xxxx → vpce-xxxx auto-added.

8. Security Groups (minimum setup)
   * ALB-SG (public) → inbound 80/443 from 0.0.0.0/0.
   * App-SG (private-app) → inbound 80/443 from ALB-SG only.
   * DB-SG (private-DB-ISO) → inbound 3306 (or DB port) from App-SG only.
   * Dev/Test private-ISO SGs → allow only intra-VPC traffic or Dev↔Test via peering as required.

9. (Optional) Network ACLs
   * Public: allow 80/443 inbound, ephemeral outbound.
   * Private: tighten to only app/db ports.

10. Validation / Testing
    * Internet Access
      * From Prod private-app → curl https://ifconfig.me returns NAT IP.
      * From Prod DB private → same command fails (isolated).
   * S3 Private Access
     * From Prod DB private → aws s3 ls s3://yourbucket works (via endpoint, no NAT).
   * Peering
     * From Dev private EC2 → ping/SSH to Test private EC2.
     * Traceroute shows pcx-…, not IGW.
   * Least Privilege
     * DB port is not reachable from Internet, only from App-SG.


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

