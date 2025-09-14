**Problem Statement:**

ABC Inc., an e-commerce platform, is experiencing rapid growth and needs to scale
its data management infrastructure. They have chosen AWS services for their
scalability and reliability. They plan to use Amazon RDS for their transactional
database, DynamoDB for real-time data, and Aurora MySQL for analytical purposes.

**Objective:**

The objective is to set up and configure data management solutions for ABC Inc.
using Amazon RDS, DynamoDB, Aurora MySQL, and Redshift, ensuring data
availability, durability, and scalability.

**Requirements:**

**Create Amazon RDS Database:**

  * Launch an Amazon RDS database instance of the MySQL type.
  * Enable automated backups for the RDS database instance to create backups
    and define the retention period.
  * Restore the RDS database instance from a backup to recover data

**Create DynamoDB and Adding Items:**

  * Create a DynamoDB table, specifying the table name and primary key.
  * Define attributes for the items to be added.
  * Enable backup and restore for the DynamoDB table to create backups for data
    protection.
  * Configure the backup settings to define the backup retention period and
    preferred backup window.

**Launch and Connect to Aurora MySQL:**

  * Launch an Amazon Aurora MySQL DB cluster.
  * Connect to the Aurora MySQL DB cluster using MySQL clients or applications.
  * Create Aurora MySQL reader instances to offload read traffic from the primary
    instance and improve performance.

**Create Redshift Cluster:**

  * Launch a Serverless Amazon Redshift cluster.
  * Learn to query data from the files stored in the S3 buckets

**Solution**

 * Amazon RDS — MySQL (create → automated backups → restore)*

  * Open AWS Console → RDS → Databases → Create database.
  * Choose Standard create. Engine: MySQL (pick the version you want).
  * Template: Production or Dev/Test (Production uses Multi-AZ options).
  * DB instance identifier: abc-mysql-prod (example).
  * Set master username & password.
  * DB instance class: e.g. db.t3.medium. Storage: choose GP3/GP2 and size (e.g. 100 GiB).
  * Network & security: choose the VPC and DB subnet group (private subnets recommended). Choose or create a Security Group that allows incoming MySQL          
    (TCP 3306) only from trusted sources (bastion EC2 or application SG). Set Public accessibility: No (recommended).
  * Backups (under Additional configuration): set Backup retention period to > 0 days (e.g. 7). Choose Preferred backup window. (Setting retention > 0    
    enables automated backups.) 
  * Click Create database.

<img width="2255" height="799" alt="image" src="https://github.com/user-attachments/assets/0dc2ba04-81b8-47a7-9a12-ed4f5c182c73" />

  *  To take manual snapshot: RDS → Databases → Select your DB → Actions → Take snapshot.
  *  To restore from snapshot: RDS → Snapshots → Select snapshot → Actions → Restore snapshot and provide a new DB instance identifier.

**DynamoDB — create table, enable backups (PITR & on-demand), add items**

  *  AWS Console → DynamoDB → Tables → Create table.
  *  Table name: Orders. Partition key: OrderId (String). (Add sort key only if needed.)
  *  Capacity mode: On-demand (recommended for variable traffic) or Provisioned with auto-scaling.
  *  Encryption: leave default or choose KMS key. Create table.
  *  Open the table → Backups tab.
  *  To enable continuous Point-in-Time Recovery (PITR): under Point-in-time recovery, click Edit → Turn on point-in-time recovery. This allows restore    
     to any second within recovery window. 
  *  To take an on-demand snapshot: Backups → Create backup → name it.
     (If you prefer scheduled backups and lifecycle, create an AWS Backup plan and add this table as a resource.)
  *  Add items (quick)
  *  DynamoDB Console → Tables → Orders → Explore items → Create item and add:
     *  OrderId = ORD001
     *  Customer = Manish
     *  Amount = 999.50

<img width="2252" height="688" alt="image" src="https://github.com/user-attachments/assets/1d1a3357-ccd8-4f50-b858-5ab42d33b4c3" />

<img width="2239" height="1004" alt="image" src="https://github.com/user-attachments/assets/4d00424a-e497-4f85-ac93-9db324a5f333" />

<img width="2242" height="1163" alt="image" src="https://github.com/user-attachments/assets/f7289953-e5eb-4157-9467-38f686ba9ba0" />


**Amazon Aurora (MySQL-compatible) — cluster, connect, create reader(s)**

  * RDS → Databases → Create database. Engine options → Amazon Aurora → Compatibility: MySQL.
  * Choose Standard create to see all options. Set DB cluster identifier abc-aurora-cluster.
  * Choose instance class for Writer (e.g. db.r6g.large) and optionally add a Reader instance during creation or add later.
  * Network & security: choose VPC/subnet group, security group (allow MySQL access from your app/bastion), and set Cluster endpoint accessibility.
  * Backup retention: choose days (Aurora uses cluster-level backups). Create cluster. 
  * Databases → select cluster → Actions → Add reader (or during cluster creation add readers). Readers attach as Aurora Replicas.

<img width="2242" height="654" alt="image" src="https://github.com/user-attachments/assets/530a0340-9734-4ebf-a036-230034fc1b2b" />

**Amazon Redshift Serverless — create workgroup/namespace, query S3 via external table or COPY**
  * IAM → Roles → Create role. Select Redshift (or Redshift Serverless) as trusted entity and attach policy with S3 & Glue permissions. Minimum     
    permissions for Spectrum/LOAD:
  * s3:GetObject, s3:ListBucket on your S3 bucket.glue:GetDatabase, glue:GetTable, glue:GetPartition if using Glue Data Catalog.
  * Name the role RedshiftServerlessRole.
  * Redshift Console → Serverless → Create namespace (choose a name). Create a workgroup under that namespace and attach the IAM role you created. Choose  
    the VPC and subnets to use.

<img width="2243" height="647" alt="image" src="https://github.com/user-attachments/assets/381b18ec-64fa-47b5-a946-5e7d8823b2f1" />

<img width="2208" height="1007" alt="image" src="https://github.com/user-attachments/assets/a6cc6ccf-9385-4d51-9a7d-aa47491911de" />
