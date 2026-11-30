# Linux command reference

| Command | Purpose |
|---|---|
| `whoami` | Current user |
| `uname -a` | Kernel/system information |
| `cat /etc/os-release` | Distribution/version |
| `hostname` | Hostname |
| `nproc` | CPU count |
| `free -h` | RAM usage |
| `df -h` | Filesystem usage |
| `uptime` | Uptime/load averages |
| `top` | Live process view |
| `ps aux --sort=-%cpu \| head` | Highest CPU processes |
| `ps aux --sort=-%mem \| head` | Highest memory processes |
| `ip addr` | Network interfaces |
| `ip route` | Routing table |
| `ping -c 4 8.8.8.8` | IP connectivity test |
| `ping -c 4 google.com` | Connectivity and DNS test |
| `ss -tulpn` | Listening sockets |
| `systemctl status nginx` | Nginx service status |
| `curl -I http://localhost` | Local HTTP response headers |
| `tail -f FILE` | Follow log output |
| `journalctl -u nginx` | Nginx service journal |
| `chmod 600 FILE` | Owner read/write only |
| `chown USER:GROUP FILE` | Change owner/group |
| `id USER` | User and group memberships |

Use `man COMMAND` or `COMMAND --help` for more information.
