**Problem Statement**:
ABC Media, a rapidly growing media company, needs a robust cloud storage solution to store and manage their large collection of media files, including images, videos, and audio clips. They have chosen Amazon Simple Storage Service (Amazon S3) as their primary storage solution due to its scalability, durability, and cost-effectiveness.

**Objective**:
The objective is to set up and configure Amazon S3 to efficiently store, manage, and replicate media files for ABC Media, ensuring high availability and durability while optimizing costs through lifecycle management.

**Requirements**:
1. Create an Amazon S3 Bucket:
   * Set up a new bucket in the desired region with a unique name and select settings for versioning, logging, and encryption.
2. Managing Objects in S3:
   * Upload media files and manage access permissions using the AWS Management Console, AWS CLI, or SDKs.
3. Lifecycle Management of S3 Objects:
   * Automate the transition of objects between storage classes based on age or usage patterns, and set expiration policies for object deletion.
4. Configure the S3 Static Website:
   * Enable hosting for static websites, upload website files, and configure bucket policies for public access.
5. Configure Replication of Objects in S3:
   * Set up cross-region replication to replicate objects to a different region for disaster recovery or low-latency access, and define replication 
     rules.

**Solution**

1. Create an Amazon S3 Bucket
   * Go to the S3 Console → Create bucket
   * Enter:
     * Bucket name: abc-media-assets-<unique-suffix>
     * Region: Choose the desired AWS region (e.g., us-east-1)
     * Settings:
     * Versioning: Enable – to retain versions of media files.
   * Server Access Logging: Enable – store logs in another S3 bucket.
   * Default Encryption: Enable SSE-S3 (or SSE-KMS for more control).
   * Block Public Access: Keep all ON initially (unless for website hosting).
   * Click Create bucket

2. Managing Objects in S3
   * Upload Media Files:
   * Use AWS Console: Drag and drop via UI.
   * Use AWS CLI:
     * aws s3 cp ./media-folder s3://abc-media-assets/ --recursive
   * Set Access Permissions:
   * Use IAM Policies or Bucket Policies to grant granular access.
   * For fine control, use Object ACLs sparingly (only when necessary).

3. Lifecycle Management of S3 Objects
   * Use Lifecycle Rules:
   * Go to the S3 bucket → Management → Lifecycle Rules
   * Create a new rule:
     * Rule name: media-storage-cost-optimization
   * Scope: Apply to all objects or use prefix (images/, videos/, etc.)
     * Example Rule Configuration:
       * After 30 days, transition to S3 Standard-IA
       * After 90 days, move to S3 Glacier Instant Retrieval
       * After 365 days, expire/delete

4. Configure the S3 Static Website
   * Enable Static Website Hosting:
   * Go to bucket → Properties → Static website hosting
   * Enable → Provide:
   * Index document: index.html
   * Error document: error.html
   * Upload your website files (index.html, CSS, JS, images, etc.)
   * Public Access Configuration:
   * Go to Permissions tab → Bucket Policy
   * Sample Policy:
<p>
{
   "Version": "2012-10-17",
   "Statement": [
     {
       "Sid": "PublicReadForStaticWebsite",
       "Effect": "Allow",
       "Principal": "*",
       "Action": "s3:GetObject",
       "Resource": "arn:aws:s3:::abc-media-assets/*"
     }
   ]
 }
<p>
   * Replace abc-media-assets with your actual bucket name.
   * ⚠️ Make sure "Block Public Access" is disabled for the bucket.

5. Configure Replication of Objects in S3
   * Pre-requisites:
   * Enable Versioning on source and destination buckets.
   * Have IAM Role with permissions to replicate.
   * Steps:
   * Go to source bucket → Management → Replication rules
   * Create rule:
   * Rule name: media-backup-replication
   * Status: Enabled
   * Prefix/filter: All files or specific media types
   * Destination: Choose another bucket in a different region
   * Permissions: Allow S3 to assume the replication IAM role
   * Optional: Replicate delete markers, existing objects, or add metadata

![image](https://github.com/user-attachments/assets/aed4f0c0-c482-4396-a355-947d85756e20)

![image](https://github.com/user-attachments/assets/160563b5-07de-4b81-9682-a40355993d0f)

![image](https://github.com/user-attachments/assets/1714a69d-ec56-46e2-be8c-0016d75c3148)

![image](https://github.com/user-attachments/assets/97dfb3c9-057a-4708-b220-ea0018d91f45)

![image](https://github.com/user-attachments/assets/b79029b5-7320-4fa5-b329-f38685612030)

![image](https://github.com/user-attachments/assets/52cbdaad-de23-443e-b04c-9a7107615194)

![image](https://github.com/user-attachments/assets/eeb8567e-7832-4970-b616-9fb556a18e38)

![image](https://github.com/user-attachments/assets/a9167a9a-832e-4f12-a1e8-12809fdbb40f)

