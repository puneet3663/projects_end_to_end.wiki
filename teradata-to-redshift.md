AWS Schema Conversion Tool (SCT) installed for schema migration
AWS Database Migration Service (DMS) Instance created

List all databases, schemas, tables, views, stored procedures, and functions in Teradata.

Identify unsupported features in Amazon Redshift (e.g., secondary indexes, triggers, etc.).

Analyze data types and storage format differences.


Prerequisites
---
Before starting the migration, ensure you have the following:

✅ AWS Account with appropriate IAM permissions
✅ Teradata Source Database (accessible from AWS)
✅ Amazon Redshift Cluster (provisioned and ready)
✅ AWS Schema Conversion Tool (SCT) installed for schema migration
✅ AWS Database Migration Service (DMS) Instance created

2. Planning the Migration
---
2.1 Identify Dependencies
List all databases, schemas, tables, views, stored procedures, and functions in Teradata.<br>
Identify unsupported features in Amazon Redshift (e.g., secondary indexes, triggers, etc.).
Analyze data types and storage format differences.<br>
2.2 Network Connectivity
Ensure AWS Direct Connect or VPN is set up if your Teradata database is on-premises.<br>
If Teradata is in AWS, ensure that your VPC security groups allow connectivity.<br>

Convert Schema Using AWS Schema Conversion Tool (SCT)<br>
---
Download & Install AWS Schema Conversion Tool (SCT).

Connect to Teradata:

Open SCT → Click File → New Project.<br>
Enter Teradata Database details.<br>
Validate the connection.<br>
Connect to Amazon Redshift:<br>

Click Add Target Database → Select Amazon Redshift.<br>
Provide Cluster Endpoint, Database Name, and Credentials.<br>
Convert the Schema:<br>

Click on Schema Conversion.<br>
SCT will analyze Teradata schema and suggest changes.<br>
Manually review and fix any unsupported objects.<br>
Apply Converted Schema to Redshift:<br>

Click Apply to Database.<br>
Verify that tables, columns, constraints, and indexes have been created.<br>

4. Set Up AWS DMS for Data Migration<br>
---
4.1 Create AWS DMS Replication Instance<br>
Go to AWS DMS Console → Click Create Replication Instance.<br>
Choose instance class based on data volume.<br>
Ensure it has access to Teradata source and Redshift target.<br>
Select VPC, Subnet Group, and Security Group.<br>
Click Create.<br>
4.2 Create AWS DMS Endpoints<br>
Source Endpoint (Teradata):

Go to AWS DMS Console → Click Endpoints → Create Endpoint.<br>
Select Source Endpoint.<br>
Choose Teradata as the database engine.<br>
Enter hostname, port, database name, username, password.<br>
Click Test Endpoint → Ensure connectivity.<br>
Target Endpoint (Amazon Redshift):<br>

Go to Endpoints → Create Endpoint.
Select Target Endpoint.
Choose Amazon Redshift.
Enter Redshift cluster details.
Provide the IAM role ARN (must have Redshift permissions).
Click Test Endpoint.
4.3 Create AWS DMS Migration Task
Go to AWS DMS Console → Click Create Task.
Choose the Replication Instance.
Select Source (Teradata) and Target (Redshift) Endpoints.
Migration type:
Full Load (for one-time migration)
Full Load + CDC (Change Data Capture) (for continuous replication)
Table Mappings:
Click Add Mapping Rule.
Select Schema and Table Name Patterns.
Enable Logging & Monitoring.
Click Create Task and start the migration.

5. Data Validation & Performance Tuning
---
5.1 Validate Data Integrity
Compare row counts between Teradata & Redshift.
Run queries to check data correctness.
Use AWS Glue DataBrew or third-party tools for validation.
5.2 Performance Optimization
Compression: Use Redshift columnar storage and appropriate encoding.
Distribution Keys: Select appropriate DISTKEY & SORTKEY for optimized queries.
Concurrency Scaling: Use Redshift Spectrum for large datasets.
Analyze & Vacuum: Run ANALYZE and VACUUM to optimize Redshift.

6. Cutover & Post-Migration Steps
---
6.1 Switchover to Amazon Redshift
Ensure the final full load & CDC replication is complete.
Redirect application connections to Redshift.
Conduct end-to-end testing before decommissioning Teradata.
6.2 Monitor & Optimize Redshift
Use AWS CloudWatch to monitor Redshift queries.
Optimize workloads and queries using Amazon Redshift Query Editor.
Implement auto-scaling and workload management (WLM).
