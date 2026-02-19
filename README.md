AWS Node Health Checker

A lightweight shell script designed to check the health status of AWS Infrastructure nodes (EC2 instances, S3 buckets and Lambda) and report key metrics. This tool helps DevOps teams monitor infrastructure health using the AWS CLI. 

🚀 Features
Checks the status of EC2 instances, S3 buckets and Lambda
Reports instance health (Running, Stopped, etc.).
Can be integrated into cron jobs for automated reporting in specific time of the day, or specific days of the week 

📋 Prerequisites
AWS CLI installed and configured.
Bash environment.
Permissions: ec2:DescribeInstances and ec2:DescribeInstanceStatus. 

⚙️ Usage
Run the script to check node health: 

./check_node_health.sh

Optional Arguments:
You can modify the script to accept parameters such as region or specific instance IDs. 

🔐 Security Warning
Do not hardcode AWS Access Keys in the script. Use aws configure to set up credentials safely or utilize IAM roles. 

🤝 Contributing
Feel free to submit pull requests for enhancements, such as sending alerts to Slack or Email. 
