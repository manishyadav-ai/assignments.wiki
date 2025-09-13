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

Create Amazon RDS Database:
● Launch an Amazon RDS database instance of the MySQL type.
● Enable automated backups for the RDS database instance to create backups
and define the retention period.
● Restore the RDS database instance from a backup to recover data

Create DynamoDB and Adding Items:
● Create a DynamoDB table, specifying the table name and primary key.
● Define attributes for the items to be added.
● Enable backup and restore for the DynamoDB table to create backups for data
protection.
● Configure the backup settings to define the backup retention period and
preferred backup window.

Launch and Connect to Aurora MySQL:
● Launch an Amazon Aurora MySQL DB cluster.
● Connect to the Aurora MySQL DB cluster using MySQL clients or applications.
● Create Aurora MySQL reader instances to offload read traffic from the primary
instance and improve performance.

Create Redshift Cluster:
● Launch a Serverless Amazon Redshift cluster.
● Learn to query data from the files stored in the S3 buckets