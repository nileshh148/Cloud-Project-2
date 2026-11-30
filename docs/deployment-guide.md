# Deployment guide

## EC2 setup
The lab used Mumbai (`ap-south-1`) and Ubuntu Server 24.04 LTS. Check current pricing and account eligibility before choosing an instance type. Restrict SSH (TCP 22) to your own IP; allow HTTP (TCP 80) only as required for the demo.

## Connect from macOS
```bash
cd ~/Downloads
chmod 400 linux-cloud-ops-key.pem
ssh -i linux-cloud-ops-key.pem ubuntu@YOUR_PUBLIC_IPV4
```
Replace the placeholder with the instance's current public IPv4 address. Never commit the private key.

## Install Nginx
```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```
Deploy `website/index.html` to `/var/www/html/index.html`, then test with `curl -I http://localhost`.

## CloudWatch Agent
Install the Ubuntu package from the official Amazon CloudWatch Agent distribution:
```bash
wget https://amazoncloudwatch-agent.s3.amazonaws.com/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
sudo dpkg -i -E ./amazon-cloudwatch-agent.deb
```
Create an EC2-trusted IAM role with the AWS-managed `CloudWatchAgentServerPolicy`, then attach it to the instance. Do not store long-lived AWS access keys on the server.

Copy `configs/amazon-cloudwatch-agent.json` to `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json`, then run:
```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json -s
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```
Look for the `CWAgent` namespace in CloudWatch. Allow several minutes for metrics to appear and verify actual data before claiming success.

## Cost
Review EC2 compute, EBS, public IPv4 and CloudWatch charges. Stopping EC2 does not remove EBS storage charges.
