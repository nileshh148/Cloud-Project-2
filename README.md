# AWS EC2 Linux Server Deployment, Monitoring & Troubleshooting

A hands-on cloud operations lab using Amazon EC2, Ubuntu Linux, Nginx and Amazon CloudWatch. The project focuses on deploying a Linux web server, administering it, monitoring system health and practising troubleshooting.

> **Evidence note:** Add your own redacted AWS screenshots to the `screenshots/` folder before treating every step as independently evidenced. Only describe CloudWatch metrics and alarms as verified if you confirmed their data/state in your AWS console.

## Architecture

```mermaid
flowchart TD
    U["Website visitor"] -->|"HTTP :80"| SG["EC2 Security Group<br/>Inbound TCP 80"]
    SG --> EC2["Amazon EC2<br/>Ubuntu Server 24.04"]
    EC2 --> N["Nginx web server"]
    N --> H["Custom HTML webpage"]
    EC2 -. "IAM instance role" .-> IAM["CloudWatchAgentServerPolicy"]
    AG["CloudWatch Agent<br/>Memory + root disk metrics"] -->|"Custom metrics"| CW["Amazon CloudWatch"]
    EC2 -->|"Basic CPU / network metrics"| CW
    EC2 --> AG
```

Editable diagram source: [architecture/architecture.mmd](architecture/architecture.mmd).

## Project goals
- Launch and connect to an Ubuntu Linux EC2 instance using SSH.
- Install and operate Nginx to serve a custom webpage.
- Practise Linux users, groups, permissions, processes, storage and networking.
- Configure the CloudWatch Agent for guest OS memory and disk metrics.
- Inspect EC2 metrics and configure a CPU alarm.
- Troubleshoot service availability and Security Group access.
- Understand AWS cost monitoring and resource cleanup.

## AWS services and technologies

| Component | Purpose |
|---|---|
| Amazon EC2 | Virtual Linux server |
| Ubuntu Server 24.04 LTS | Server operating system |
| Security Groups | Control inbound network traffic |
| AWS IAM instance role | Grants the agent permission to publish metrics |
| CloudWatch Agent | Collects guest OS memory and disk metrics |
| Amazon CloudWatch | Metrics and alarm visibility |
| Nginx | Web server |
| SSH | Remote server administration |

## Implementation summary

### 1. EC2 and Nginx
- Launched an Ubuntu Server 24.04 LTS instance in Mumbai (`ap-south-1`).
- Connected from macOS using SSH and a key pair.
- Installed, enabled and started Nginx.
- Deployed a custom HTML page.
- Allowed HTTP on TCP port 80 through the instance Security Group.
- Verified the page in a browser and tested the local service with `curl`.

### 2. Linux administration
Practised OS and host inspection, user/group management, file ownership and permissions, process/resource inspection, network interfaces and routes, listening ports, and Nginx/system logs.

### 3. CloudWatch monitoring
Installed the CloudWatch Agent, configured an EC2 IAM role using the AWS-managed `CloudWatchAgentServerPolicy`, and prepared collection of memory and root filesystem usage metrics. EC2 basic monitoring provides instance metrics such as CPU utilization and network activity.

### 4. Troubleshooting exercises
- Stopped Nginx, diagnosed the inactive service and restored it.
- Practised diagnosing an HTTP access issue involving the EC2 Security Group, then restored the HTTP rule.
- Inspected Nginx access/error logs and the system journal.

## Useful commands

```bash
# Service health
sudo systemctl status nginx
sudo systemctl is-active nginx
curl -I http://localhost
sudo ss -tulpn | grep :80

# System resources and processes
free -h
df -h
uptime
top
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head

# Networking
ip addr
ip route
ping -c 4 8.8.8.8
ping -c 4 google.com

# Logs
sudo tail -n 20 /var/log/nginx/access.log
sudo tail -n 20 /var/log/nginx/error.log
sudo journalctl -u nginx --since "1 hour ago"

# CloudWatch Agent status
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

## Repository structure

- `architecture/` — editable architecture diagram.
- `configs/` — CloudWatch Agent JSON configuration example.
- `docs/` — deployment, troubleshooting and Linux command notes.
- `website/` — sample HTML page served by Nginx.
- `screenshots/` — add your own project evidence.

## Evidence to add

Add screenshots you personally captured, with sensitive details redacted:
1. EC2 instance details.
2. Custom Nginx webpage in a browser.
3. Nginx service status and successful local `curl`.
4. CloudWatch EC2 CPU metric.
5. `CWAgent` memory and disk metrics, if verified.
6. CPU alarm and its state, if verified.
7. Nginx outage/recovery and Security Group troubleshooting evidence.

Never upload your `.pem` private key, AWS credentials, passwords, tokens or secrets.

## Cost awareness

Potential charges include EC2 compute, EBS storage, public IPv4 usage, CloudWatch custom metrics, alarms and log ingestion. Check current account/Region pricing and AWS Billing. Stopping EC2 reduces compute usage but does not remove EBS storage charges or every possible networking charge. Delete resources only after confirming they are no longer needed.

## Further improvements
- Add HTTPS with a domain and TLS certificate.
- Add an SNS notification path after reviewing costs.
- Automate deployment and configuration management.
- Add CloudWatch log collection only when needed and after checking pricing.
