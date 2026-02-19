AWS Resource Usage Monitor

A lightweight shell script designed to report the usage of AWS Infrastructure resourses (EC2 instances, S3 buckets, IAM users and Lambda) and report key metrics. This tool helps DevOps teams monitor the usage of AWS infrastructure  using the AWS CLI. 

🚀 Features
Checks the status of EC2 instances, S3 buckets, list IAM users and Lambda
Reports instance
Can be integrated into cron jobs for automated reporting in specific time of the day, or specific days of the week 

📋 Prerequisites
AWS CLI installed and configured.
Bash environment.
Permissions: ec2:DescribeInstances and ec2:DescribeInstanceStatus. 

⚙️ Usage
Run the script to check node health: 

./AWS-Usage-Monitor.sh

Optional Arguments:
You can modify the script to accept parameters such as region or specific instance IDs. 

🔐 Security Warning
Do not hardcode AWS Access Keys in the script. Use aws configure to set up credentials safely or utilize IAM roles. 

🤝 Contributing
Feel free to submit pull requests for enhancements, such as sending alerts to Slack or Email. 
