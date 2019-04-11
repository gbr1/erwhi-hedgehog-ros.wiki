# 1. Create S3 buckets
1. Go to [console.aws.amazon.com/s3](https://console.aws.amazon.com/s3).
2. Press on **+ Create bucket**
3. **Name it** with a unique name (e.g. _erwhi-source_), choose a **Region** and press **next**
4. Choose your settings basing on your requirements and press **next**
5. If you want your S3 Bucket private, **check all marks** and "**Do not grant ...**".  Then press **next**
6. Review if everything is ok! Then press **Create bucket**
7. You have successfully created a S3 bucket to contain source files of your Erwhi robot.
8. Repeat steps ***from 2 to 6*** to create an output bucket used for logs and bags (e.g. _erwhi-output_).
9. You have successfully created a S3 bucket to contain output files of your running Erwhi robot.

# 2. Create a policy and a role for AWS Robomaker
1. Go to [console.aws.amazon.com/iam/policies](https://console.aws.amazon.com/iam/home#/policies)
