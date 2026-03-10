💾 AWS EBS Management: Volume Lifecycle & Data Protection

This repository documents the hands-on process of managing Amazon Elastic Block Store (EBS) volumes. 
The lab covers provisioning a high-performance volume, attaching it to an EC2 instance, and implementing a backup strategy using EBS Snapshots.
  
🚀 Lab Overview
  
In this project, I configured a persistent block storage solution for an Linux-based web server. 
I focused on ensuring the storage was properly attached and backed up for disaster recovery.
Core Components:
Region: Asia Pacific (Sydney) ap-southeast-2
Instance ID: i-0a49c7b3cdffa06ac
Volume ID: vol-05e2d89684cebd9c4 (100 GiB, gp3)
Snapshot ID: snap-050ac2a326b5273ba
  
🛠️ Step-by-Step Implementation
1. Provisioning & AttachmentI created a 100 GiB gp3 volume to handle high-throughput workloads.
Action: Attached the volume to the instance at device path /dev/sdf.
Success: Verified the attachment via the AWS Console, ensuring the volume state changed to "In-use."
    
 2.Data Protection:
(Snapshotting)To ensure data durability, I created a manual snapshot named internsnapshot.
 Progress: Monitored the snapshot status until it reached 100% completion.
 Outcome: This snapshot serves as a point-in-time backup that can be used to restore the volume or migrate it to another Availability Zone.
      
💡 Key Technical Takeaways:
    
AZ Alignment: Learned that EBS volumes must be in the same Availability Zone (in this case, ap-southeast-2c) as the EC2 instance to be attached.gp3 
    
Performance: Utilized the gp3 type to gain independent control over IOPS and throughput, optimizing for both performance and cost.
  
Snapshot Recovery: Confirmed that snapshots are stored in Amazon S3, providing 99.999999999% durability.
