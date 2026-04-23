### What is it?
Object storage service for the internet. Unlimited scaling, 99.999999999% durability.

### Key Exam Essentials 📸
![S3 Storage Classes](../images/s3-storage-classes.png)

### SAA Decision Factors
* **Static Website?** Enable Static Website Hosting on the bucket.
* **Cost Savings?** Use **Lifecycle Policies** to move older data to Glacier.
* **Security?** Use **Bucket Policies** for cross-account access or **IAM Policies** for internal users.

### "Gotchas" (Limits & Numbers)
* **Max Object Size:** 5 TB.
* **Consistency:** Strong consistency for all operations (Read-after-Write).
* **Glacier Retrieval:** Expedited (1-5 min), Standard (3-5 hr), Bulk (5-12 hr).