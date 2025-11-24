# CloudOptimizationProject

AWS Cloud Optimization Project


Identifying Stale EBS Snapshots
In this example, we'll create a Lambda function that identifies EBS snapshots that are no longer associated with any active EC2 instance and deletes them to save on storage costs.

Description:
The Lambda function fetches all EBS snapshots owned by the same account ('self') and also retrieves a list of active EC2 instances (running and stopped). For each snapshot, it checks if the associated volume (if exists) is not associated with any active instance. If it finds a stale snapshot, it deletes it, effectively optimizing storage costs.

Writing a script to identify all unused resources in AWS Accounts
All stale EBS snapshots, after deleting Ec2 instances

Project Scope:

If i have Ec2 Instances, Volumes and Snapshots in my AWS account, Describe all the snapshots, if snapshot is not attached to a volume that has Ec2 instance then dete that snapshot
If snapshot is attached to an volume/ec2 instance then do not delete it

Solution: Create a Lambda Function and do a Trigger from Cloud Watch Ec2 Instances and trigger it once 15 days to delete all stale Snapshots

Create Ec2 instances, create 2 Volumes and attach to Ec2 and 2 snapshots.


