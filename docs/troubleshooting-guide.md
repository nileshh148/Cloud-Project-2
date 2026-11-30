# Troubleshooting exercises

Only perform these controlled tests on your own lab instance and restore settings immediately.

## 1. Nginx service stopped
```bash
sudo systemctl status nginx
sudo systemctl is-active nginx
sudo systemctl start nginx
sudo systemctl is-active nginx
curl -I http://localhost
``
A stopped service can make the website unavailable. Start it and validate the response.

## 2. HTTP blocked by Security Group
If the public website fails, test locally:
```bash
curl -I http://localhost
sudo ss -tulpn | grep :80
``
If local HTTP works, inspect the attached Security Group's inbound TCP port 80 rule. Restore the rule after testing. Keep SSH restricted to your own IP.

## 3. Inspect logs
```bash
sudo tail -n 20 /var/log/nginx/access.log
sudo tail -n 20 /var/log/nginx/error.log
sudo journalctl -u nginx --since "1 hour ago"
sudo journalctl -p err -n 20
``
`access.log` records requests and response codes; `error.log` contains Nginx errors; `journalctl` shows service/system journal entries.

## Suggested investigation order
1. Confirm EC2 is running.
2. Confirm SSH access.
3. Check Nginx status.
4. Test local HTTP with curl.
5. Check the port 80 listener.
6. Inspect Security Group inbound rules.
7. Inspect logs.
8. Check CloudWatch metrics for resource pressure.
