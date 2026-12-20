# Complete System Administrator Interview Questions & Answers

## 1. Linux Administration

### 1. What is Linux?
Linux is an open-source operating system used for servers, desktops, cloud infrastructure, and data centers. It is known for stability, security, flexibility, and performance.

### 2. What Linux distributions have you worked with?
I have experience working with AlmaLinux, CentOS, Ubuntu, Debian, and RHEL.

### 3. What is the difference between Linux and Windows Server?
- Linux is mostly open-source, while Windows Server is a commercial operating system.
- Linux commonly uses Bash and Shell scripting, while Windows uses PowerShell.
- Linux commonly uses Apache and Nginx, while Windows uses IIS.
- Linux uses RPM and DEB package managers, while Windows uses MSI and other installation packages.

### 4. How do you check server uptime?
```bash
uptime
```

### 5. How do you check CPU and memory usage?
```bash
top
htop
free -h
vmstat
```

### 6. How do you check disk usage?
```bash
df -h
du -sh /home/*
lsblk
```

### 7. What is an inode in Linux?
An inode stores file metadata such as ownership, permissions, file size, timestamps, and pointers to data blocks. Every file and directory has an inode number.

Check inode usage:
```bash
df -i
```

### 8. What is LVM?
LVM stands for Logical Volume Manager. It allows us to manage disk storage flexibly by creating, extending, and resizing logical volumes.

### 9. What is the difference between a hard link and a soft link?
- Hard link points to the same inode as the original file.
- Soft link points to the original file path.

Commands:
```bash
ln file1 hardlink
ln -s file1 softlink
```

### 10. How do you check running services?
```bash
systemctl status httpd
systemctl list-units --type=service
```

### 11. How do you restart a service?
```bash
systemctl restart httpd
systemctl status httpd
```

### 12. How do you check listening ports?
```bash
ss -tulnp
```

### 13. How do you check system logs?
```bash
journalctl -xe
journalctl -u httpd
tail -f /var/log/messages
```

### 14. What is SELinux?
SELinux stands for Security-Enhanced Linux. It provides an additional security layer by enforcing access control policies.

Three modes:
- Enforcing: Policies are enforced.
- Permissive: Violations are logged but not blocked.
- Disabled: SELinux is disabled.

Commands:
```bash
getenforce
sestatus
setenforce 0
setenforce 1
```

### 15. How do you create a user with sudo access?
For RHEL/AlmaLinux:
```bash
useradd david
passwd david
usermod -aG wheel david
```

For Ubuntu:
```bash
useradd david
passwd david
usermod -aG sudo david
```

### 16. How do you check failed login attempts?
```bash
lastb
grep "Failed password" /var/log/secure
```

On Ubuntu:
```bash
grep "Failed password" /var/log/auth.log
```

### 17. What is the difference between cron and systemd timers?
Cron is used to schedule recurring jobs. Systemd timers schedule tasks through systemd and provide service management and logging integration.

### 18. How do you schedule a cron job?
```bash
crontab -e
```

Example: Run a script every day at midnight.
```bash
0 0 * * * /root/backup.sh
```

### 19. What is the difference between RPM and DPKG?
- RPM is used to manage packages on RHEL-based distributions.
- DPKG is used to manage packages on Debian-based distributions.

### 20. What is the difference between YUM, DNF, and APT?
- YUM and DNF are package managers used in RHEL-based distributions.
- APT is used in Debian and Ubuntu.
- DNF is the modern successor to YUM.

### 21. How do you check the Linux kernel version?
```bash
uname -r
uname -a
```

### 22. How do you check mounted filesystems?
```bash
mount
findmnt
df -h
```

### 23. How do you check running processes?
```bash
ps aux
ps -ef
```

### 24. How do you kill a process?
```bash
kill PID
kill -9 PID
```
Use SIGKILL only when normal termination does not work.

### 25. What is the difference between chmod and chown?
- chmod changes file or directory permissions.
- chown changes file or directory ownership.

```bash
chmod 755 file
chown user:group file
```

### 26. What is the difference between a soft reboot and a hard reboot?
A normal reboot shuts down services and restarts the operating system cleanly. A hard reboot forces a restart and may cause data loss or filesystem issues.

### 27. What is swap memory?
Swap is disk space used as virtual memory when physical RAM is insufficient. It is slower than RAM.

```bash
free -h
swapon --show
```

### 28. How do you check server logs for an out-of-memory event?
```bash
journalctl -k | grep -i oom
dmesg | grep -i kill
```

### 29. What is SSH?
SSH stands for Secure Shell. It is used to securely access and manage remote Linux servers.

Default port: 22.

### 30. How do you check SSH service status?
```bash
systemctl status sshd
```

## 2. Windows Server Administration

### 31. What is Windows Server?
Windows Server is a Microsoft operating system used to manage users, networks, applications, file sharing, Active Directory, and other server services.

### 32. What is Active Directory?
Active Directory is a Microsoft directory service used to centrally manage users, computers, groups, authentication, and permissions.

### 33. What is DNS in Windows Server?
DNS resolves domain names into IP addresses. Windows Server can provide DNS services for internal networks and domain environments.

### 34. What is DHCP?
DHCP automatically assigns IP addresses and other network configuration details to client devices.

### 35. What is Group Policy?
Group Policy is used to centrally manage user and computer configurations, including password policies, security settings, and software restrictions.

### 36. How do you check IP configuration in Windows?
```powershell
ipconfig /all
```

### 37. How do you check network connectivity in Windows?
```powershell
ping 8.8.8.8
tracert google.com
nslookup google.com
```

### 38. How do you check running services in Windows?
```powershell
Get-Service
```

### 39. How do you check listening ports in Windows?
```powershell
netstat -ano
```

### 40. What is RDP?
RDP stands for Remote Desktop Protocol. It allows administrators to remotely access and manage Windows servers.

Default port: TCP 3389.

### 41. How do you restart a Windows service?
```powershell
Restart-Service -Name "ServiceName"
```

### 42. How do you check Windows event logs?
```powershell
Get-EventLog -LogName System -Newest 20
```

## 3. Web Hosting and Control Panels

### 43. What is cPanel?
cPanel is a web hosting control panel used to manage websites, email accounts, databases, FTP, domains, and SSL certificates.

### 44. What is WHM?
WHM stands for Web Host Manager. It is used for server-level administration, account creation, package management, and hosting account management.

### 45. What is Plesk?
Plesk is a web hosting control panel used to manage websites, domains, email accounts, databases, DNS, and SSL certificates.

### 46. What is DirectAdmin?
DirectAdmin is a lightweight hosting control panel used to manage websites, email accounts, DNS, databases, and FTP.

### 47. What is the difference between cPanel, Plesk, and DirectAdmin?
- cPanel: Popular Linux hosting control panel with WHM for server administration.
- Plesk: Supports Linux and Windows hosting environments.
- DirectAdmin: Lightweight Linux hosting control panel with Admin, Reseller, and User levels.

### 48. What is Apache?
Apache is an open-source web server used to serve websites over HTTP and HTTPS.

### 49. What is Nginx?
Nginx is a high-performance web server that can also work as a reverse proxy, load balancer, and caching server.

### 50. What is IIS?
IIS stands for Internet Information Services. It is Microsoft's web server used to host websites and applications on Windows Server.

### 51. What is the difference between Apache and Nginx?
- Apache commonly uses a process/thread-based architecture.
- Nginx uses an event-driven architecture.
- Nginx is commonly used as a reverse proxy and load balancer.
- Apache supports .htaccess, while Nginx does not natively support it.

### 52. What is PHP-FPM?
PHP-FPM stands for PHP FastCGI Process Manager. It manages PHP worker processes and executes PHP applications efficiently.

### 53. What is a virtual host?
A virtual host allows multiple websites to run on the same web server using different domain names or IP addresses.

### 54. How do you test Apache configuration?
RHEL/AlmaLinux:
```bash
httpd -t
systemctl status httpd
```

Ubuntu/Debian:
```bash
apachectl configtest
systemctl status apache2
```

### 55. How do you test Nginx configuration?
```bash
nginx -t
systemctl status nginx
```

### 56. What is a 500 Internal Server Error?
It indicates an internal server-side error. Possible causes include PHP errors, incorrect permissions, application errors, or configuration problems.

### 57. What is the difference between 403 and 404 errors?
- 403: Access to the requested resource is forbidden.
- 404: Requested resource was not found.

### 58. What is a 502 Bad Gateway error?
It occurs when a proxy server receives an invalid response from an upstream server, such as PHP-FPM or an application backend.

### 59. What is a 503 Service Unavailable error?
It indicates that the server is temporarily unable to handle requests due to maintenance, overload, or unavailable backend services.

### 60. What is a reverse proxy?
A reverse proxy receives client requests and forwards them to backend servers. Nginx and Apache can work as reverse proxies.

### 61. What is load balancing?
Load balancing distributes incoming traffic across multiple servers to improve availability, performance, and scalability.

### 62. What is SSL/TLS?
SSL/TLS encrypts communication between a client and a server. HTTPS uses TLS to protect website traffic.

### 63. What is a wildcard SSL certificate?
A wildcard SSL certificate secures a domain and its first-level subdomains, for example example.com and shop.example.com.

### 64. How do you check an SSL certificate?
```bash
openssl s_client -connect example.com:443 -servername example.com
```

## 4. Mail Server Administration

### 65. How does a mail server work?
1. The sender creates an email in an email client.
2. The email client submits it to the outgoing SMTP server.
3. The sending mail server checks the recipient domain's MX record.
4. DNS resolves the recipient mail server.
5. The sending server connects to the recipient server using SMTP.
6. The recipient server accepts and stores the email.
7. The recipient accesses the email using IMAP or POP3.

### 66. What is SMTP?
SMTP stands for Simple Mail Transfer Protocol. It is used to send and relay emails between mail servers and from email clients to mail servers.

### 67. What is IMAP?
IMAP is used to access and synchronize emails stored on the mail server across multiple devices.

### 68. What is POP3?
POP3 is used to retrieve emails from a mail server, generally by downloading them to an email client.

### 69. What is the difference between SMTP, IMAP, and POP3?
- SMTP: Used to send emails.
- IMAP: Used to access and synchronize emails.
- POP3: Used to retrieve emails, usually by downloading them.

### 70. What are the important mail server ports?

| Protocol | Port | Purpose |
|---|---:|---|
| SMTP | 25 | Server-to-server email transfer |
| SMTP Submission | 587 | Client email submission |
| SMTPS | 465 | SMTP over implicit TLS |
| POP3 | 110 | Retrieve emails |
| POP3S | 995 | Secure POP3 |
| IMAP | 143 | Access emails |
| IMAPS | 993 | Secure IMAP |

### 71. What is an MX record?
An MX record specifies which mail server receives emails for a domain.

```bash
dig MX example.com
```

### 72. What are SPF, DKIM, and DMARC?
- SPF: Specifies which servers are authorized to send emails for a domain.
- DKIM: Adds a cryptographic signature to outgoing emails.
- DMARC: Defines how receiving servers should handle emails that fail SPF/DKIM alignment and provides reporting.

### 73. What is an email queue, and how do you check the Exim mail queue?
An email queue stores emails that are waiting to be delivered or retried.

In Exim:
```bash
exim -bp
exim -bpc
```

### 74. What is a mail bounce?
A bounce occurs when an email cannot be delivered to the recipient.

Common reasons:
- Invalid recipient address.
- Recipient mailbox full.
- Destination server rejecting the email.
- IP address blacklisted.
- SPF/DKIM/DMARC failure.
- DNS or routing issues.

### 75. How do you troubleshoot emails not being delivered?
1. Check whether the email is present in the mail queue.
2. Check Exim service status.
3. Check mail logs.
4. Verify MX records.
5. Check SPF, DKIM, and DMARC.
6. Check server IP reputation and blacklists.
7. Verify firewall and SMTP connectivity.
8. Review the exact delivery error.

Commands:
```bash
systemctl status exim
exim -bp
tail -f /var/log/exim_mainlog
dig MX example.com
```

### 76. What is the difference between Exim and Postfix?
Both are Mail Transfer Agents (MTAs).
- Exim is commonly used in cPanel hosting environments.
- Postfix is widely used in Linux mail server environments.
- Both handle email routing and delivery.

### 77. What is a PTR record?
A PTR record performs reverse DNS resolution, mapping an IP address to a hostname. It is important for mail server reputation and email delivery.

### 78. What happens if SMTP port 25 is blocked?
Mail servers may be unable to deliver emails directly to external mail servers. We need to check firewall rules, cloud provider restrictions, and network connectivity.

### 79. What is a Mail Transfer Agent?
An MTA is software responsible for transferring emails between mail servers. Examples include Exim and Postfix.

### 80. What is a Mail Delivery Agent?
An MDA delivers incoming emails to the recipient's mailbox. Dovecot can provide mailbox delivery and access services.

### 81. What is greylisting?
Greylisting temporarily rejects an email from an unfamiliar sender. A legitimate sending server retries delivery later, after which the message may be accepted.

### 82. How do you check mail logs?
```bash
tail -f /var/log/exim_mainlog
tail -f /var/log/maillog
```

## 5. DNS, Networking and Routing

### 83. What is DNS?
DNS stands for Domain Name System. It translates domain names into IP addresses.

### 84. Explain different DNS records.

| Record | Purpose |
|---|---|
| A | Domain to IPv4 |
| AAAA | Domain to IPv6 |
| MX | Mail server |
| CNAME | Alias record |
| TXT | Text verification, SPF, DKIM |
| NS | Authoritative nameserver |
| PTR | Reverse DNS |
| SOA | DNS zone information |
| SRV | Service location |

### 85. What happens when you type a domain name in a browser?
The browser checks its DNS cache. If necessary, it queries a recursive DNS resolver to obtain the IP address. It then connects to the destination server and sends an HTTP or HTTPS request.

### 86. What is the difference between public IP and private IP?
- Public IP: Used for communication over the internet.
- Private IP: Used inside private networks.

Private IPv4 ranges:
- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

### 87. What is NAT?
NAT stands for Network Address Translation. It translates private IP addresses into public IP addresses and vice versa.

### 88. What is a gateway?
A gateway is a network device or router that forwards traffic from one network to another.

### 89. What is routing?
Routing is the process of selecting a network path for forwarding packets between different networks.

```bash
ip route
route -n
```

### 90. What is the difference between TCP and UDP?
- TCP is connection-oriented and provides reliable delivery.
- UDP is connectionless and does not guarantee delivery.
- TCP is used for SSH, HTTP, HTTPS, and SMTP.
- UDP is commonly used for DNS queries, streaming, and VoIP.

### 91. What is the difference between IPv4 and IPv6?
IPv4 uses 32-bit addresses, while IPv6 uses 128-bit addresses and provides a much larger address space.

### 92. What is a subnet mask?
A subnet mask identifies the network and host portions of an IPv4 address.

Example:
```text
IP:          192.168.1.10
Subnet Mask: 255.255.255.0
CIDR:        /24
```

### 93. What is a firewall?
A firewall controls incoming and outgoing network traffic based on security rules.

Examples:
- CSF
- Firewalld
- UFW
- iptables
- AWS Security Groups

### 94. How do you check whether a port is open?
```bash
ss -tulnp
nc -zv example.com 443
telnet example.com 25
```

### 95. What are the important server ports?

| Service | Port |
|---|---:|
| FTP | 20, 21 |
| SSH | 22 |
| SMTP | 25 |
| DNS | 53 TCP/UDP |
| DHCP | 67, 68 |
| HTTP | 80 |
| POP3 | 110 |
| NTP | 123 |
| IMAP | 143 |
| HTTPS | 443 |
| SMTPS | 465 |
| SMTP Submission | 587 |
| MySQL | 3306 |
| RDP | 3389 |
| PostgreSQL | 5432 |
| Redis | 6379 |
| IMAPS | 993 |
| POP3S | 995 |
| cPanel | 2082, 2083 |
| WHM | 2086, 2087 |
| Plesk | 8443 |
| DirectAdmin | 2222 |

### 96. What is traceroute?
Traceroute identifies the network hops between the source and destination.

```bash
traceroute google.com
```

### 97. What is the difference between ping and traceroute?
- Ping checks whether a destination is reachable and measures latency.
- Traceroute identifies the network path and intermediate hops.

### 98. How do you troubleshoot a website that is not accessible?
1. Check DNS resolution.
2. Ping the server IP.
3. Check network routing.
4. Verify ports 80 and 443.
5. Check firewall rules.
6. Check Apache/Nginx status.
7. Verify SSL certificates.
8. Check web server logs.

Commands:
```bash
dig example.com
ping example.com
traceroute example.com
curl -I https://example.com
ss -tulnp
```

### 99. What is the difference between DNS and DHCP?
DNS resolves domain names into IP addresses. DHCP automatically assigns IP addresses and network configuration to client devices.

### 100. What is a DNS propagation delay?
It is the time taken for DNS changes to become visible across recursive DNS resolvers. Cached records and TTL values affect how quickly changes are seen.

### 101. What is the difference between authoritative and recursive DNS servers?
- Authoritative DNS servers provide the actual DNS records for a domain.
- Recursive DNS resolvers retrieve answers on behalf of clients by querying other DNS servers when needed.

## 6. MySQL and Database Administration

### 102. What is MySQL?
MySQL is an open-source relational database management system used to store and manage application data.

### 103. How do you check MySQL service status?
```bash
systemctl status mariadb
```

Or:
```bash
systemctl status mysqld
```

### 104. How do you check MySQL processes?
```sql
SHOW PROCESSLIST;
```

### 105. What is a slow query?
A slow query is a database query that takes longer than expected to execute. It can affect application performance.

### 106. How do you troubleshoot high MySQL CPU usage?
1. Check server CPU and memory.
2. Check MySQL process list.
3. Identify long-running queries.
4. Check slow query logs.
5. Review indexes and query execution plans.
6. Check database connections and configuration.

### 107. What is MySQL replication?
MySQL replication copies data from a source server to one or more replica servers. It is used for high availability, read scaling, and data redundancy.

### 108. What is the difference between mysqldump and physical backup?
- mysqldump creates a logical SQL backup.
- Physical backup copies database files or uses database-aware physical backup tools.

### 109. How do you take a MySQL backup?
```bash
mysqldump -u root -p database_name > backup.sql
```

Restore:
```bash
mysql -u root -p database_name < backup.sql
```

### 110. What is the difference between MyISAM and InnoDB?
- MyISAM does not support transactions or foreign keys.
- InnoDB supports transactions, foreign keys, and row-level locking.
- InnoDB provides crash recovery and is commonly preferred for transactional applications.

### 111. What is a database index?
An index improves data retrieval speed by allowing the database to locate records more efficiently. However, indexes require additional storage and can increase the cost of INSERT, UPDATE, and DELETE operations.

### 112. What is a database transaction?
A transaction is a group of database operations treated as a single unit. In InnoDB, transactions follow ACID properties: Atomicity, Consistency, Isolation, and Durability.

## 7. FTP and File Transfer

### 113. What is FTP?
FTP stands for File Transfer Protocol. It is used to transfer files between a client and server.

### 114. What is the difference between FTP, FTPS, and SFTP?
- FTP: Standard file transfer protocol.
- FTPS: FTP secured using TLS/SSL.
- SFTP: File transfer over SSH.

### 115. What are FTP active and passive modes?
- Active mode: The server initiates the data connection to the client.
- Passive mode: The client initiates both control and data connections.

Passive mode is commonly preferred because it works better with NAT and client-side firewalls.

### 116. How do you troubleshoot FTP connection issues?
1. Check FTP service status.
2. Verify firewall ports.
3. Check passive port range.
4. Verify username and password.
5. Check directory permissions.
6. Review FTP logs.

### 117. What is the default FTP port?
TCP 21 is the FTP control port. TCP 20 is traditionally used for data transfer in active FTP mode.

## 8. AWS and Cloud Infrastructure

### 118. What is AWS?
AWS stands for Amazon Web Services. It is a cloud computing platform that provides virtual servers, storage, networking, databases, and other infrastructure services.

### 119. What is EC2?
EC2 provides virtual servers in AWS. We can launch, configure, manage, and scale server instances.

### 120. What is an EBS volume?
EBS is block storage used with EC2 instances. It can be used for operating systems, applications, and databases.

### 121. What is S3?
S3 is an object storage service used to store backups, files, images, logs, and static website content.

### 122. What is a Security Group?
A Security Group acts as a virtual firewall for AWS resources. It controls inbound and outbound traffic.

### 123. What is a VPC?
A Virtual Private Cloud provides an isolated virtual network in AWS where we can launch and manage resources.

### 124. What is the difference between public and private subnets?
- Public subnet: Has a route to an Internet Gateway.
- Private subnet: Does not have a direct route to an Internet Gateway for general internet access. It may use NAT for outbound internet connectivity.

### 125. What is an Elastic IP?
An Elastic IP is a static public IPv4 address that can be associated with AWS resources such as EC2 instances.

### 126. What is an Application Load Balancer?
An Application Load Balancer distributes HTTP/HTTPS traffic across multiple targets, such as EC2 instances.

### 127. What is AWS CloudWatch?
CloudWatch monitors AWS resources and applications using metrics, logs, dashboards, and alarms.

### 128. How do you troubleshoot an EC2 instance that is not accessible?
1. Check EC2 instance status.
2. Check system and instance status checks.
3. Verify Security Group rules.
4. Check Network ACLs and route tables.
5. Verify public/private IP configuration.
6. Check SSH or RDP service.
7. Review system logs and cloud monitoring.

### 129. What is IAM in AWS?
IAM stands for Identity and Access Management. It controls access to AWS services and resources through users, roles, groups, and policies.

### 130. What is an Internet Gateway?
An Internet Gateway allows communication between a VPC and the internet when appropriate routes and security rules are configured.

### 131. What is a NAT Gateway?
A NAT Gateway allows resources in a private subnet to initiate outbound internet connections without accepting unsolicited inbound internet connections.

## 9. Virtualization Technologies

### 132. What is virtualization?
Virtualization allows multiple virtual machines to run on a single physical server using a hypervisor.

### 133. What is a hypervisor?
A hypervisor is software that creates and manages virtual machines.

### 134. What is the difference between Type 1 and Type 2 hypervisors?
- Type 1: Runs directly on physical hardware. Examples: VMware ESXi and Hyper-V.
- Type 2: Runs on top of an operating system. Examples: VirtualBox and VMware Workstation.

### 135. What is VMware ESXi?
VMware ESXi is a Type 1 hypervisor used to create and manage virtual machines.

### 136. What is KVM?
KVM stands for Kernel-based Virtual Machine. It is a Linux virtualization technology that allows Linux systems to run virtual machines.

### 137. What is Proxmox?
Proxmox VE is an open-source virtualization platform supporting KVM virtual machines and LXC containers.

### 138. What is the difference between a snapshot and a backup?
- Snapshot: Captures a point-in-time state of a virtual machine or disk.
- Backup: Creates a recoverable copy of data or the entire system.

A snapshot should not be treated as a replacement for a proper backup.

### 139. What is a virtual machine?
A virtual machine is a software-based computer that runs its own operating system and applications using virtualized hardware resources.

### 140. What is the difference between a virtual machine and a container?
- Virtual machines run separate guest operating systems.
- Containers share the host operating system kernel.
- Containers are generally lighter and faster to start.
- VMs provide stronger operating system isolation.

## 10. Shell Scripting and PHP

### 141. What is Shell scripting?
Shell scripting is used to automate Linux administration tasks such as backups, monitoring, log analysis, and service management.

### 142. Write a simple shell script to check disk usage.
```bash
#!/bin/bash

DISK=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')

if [ "$DISK" -gt 80 ]; then
    echo "Warning: Disk usage is above 80%"
else
    echo "Disk usage is normal"
fi
```

### 143. How do you schedule a shell script?
```bash
crontab -e
```

Example:
```bash
*/5 * * * * /root/check_disk.sh
```

### 144. How do you check PHP version?
```bash
php -v
```

### 145. What is the difference between PHP and MySQL?
PHP is a server-side programming language, while MySQL is a database management system.

### 146. What is a PHP extension?
A PHP extension adds functionality to PHP, such as database connectivity, image processing, or encryption.

### 147. How do you check installed PHP modules?
```bash
php -m
```

## 11. Troubleshooting and Real-Time Scenarios

### 148. A website is down or not loading, but the server is reachable. How will you troubleshoot it?
My approach:

1. Check whether the issue is affecting one website or the entire server.
2. Verify DNS resolution.
3. Check server load and resource usage.
4. Check whether ports 80 and 443 are listening.
5. Check Apache/Nginx service status.
6. Check PHP-FPM and database services.
7. Review web server and application logs.
8. Check firewall, network connectivity, and SSL.
9. Identify the root cause and restore the service.

Commands:
```bash
uptime
free -h
df -h
top
ss -tulnp
systemctl status httpd
systemctl status nginx
systemctl status mariadb
curl -I https://example.com
```

### 149. A Linux server is showing high load. How will you troubleshoot it?
I will start with:

```bash
uptime
top
htop
free -h
iostat -xz 1 5
vmstat 1 5
```

Then:
- Identify processes consuming CPU and memory.
- Check disk I/O and wait time.
- Check MySQL queries and connections.
- Review web server logs.
- Identify whether the issue is caused by traffic, application errors, or resource exhaustion.

### 150. A server is not responding to SSH. What will you do?
1. Check whether the server is reachable.
2. Verify network connectivity.
3. Check whether port 22 is accessible.
4. Check firewall and Security Group rules.
5. Check SSH service status through console access.
6. Review authentication logs.
7. Restart SSH only if necessary after identifying the issue.

```bash
ping SERVER_IP
nc -zv SERVER_IP 22
systemctl status sshd
```

### 151. A website is showing a 403 error. How will you troubleshoot it?
- Check file and directory permissions.
- Check ownership.
- Check Apache/Nginx configuration.
- Check .htaccess.
- Check SELinux policies.
- Review web server error logs.

### 152. A website is showing a 502 error. What will you check?
- Nginx configuration.
- PHP-FPM status.
- Backend application status.
- Upstream connection settings.
- PHP-FPM logs.
- Server resource usage.

### 153. Email is not going out from the server. What will you check?
```bash
systemctl status exim
exim -bp
tail -f /var/log/exim_mainlog
dig MX recipientdomain.com
nc -zv recipient-mail-server 25
```

I will also check the SMTP queue, DNS, firewall, IP reputation, and bounce messages.

### 154. A server disk is full. How will you troubleshoot it?
```bash
df -h
df -i
du -sh /var/*
du -sh /home/*
find /var/log -type f -size +100M
```

I will identify large files, logs, backups, or temporary files and clean them safely after verifying their purpose.

### 155. The server is running out of memory. What will you do?
```bash
free -h
top
ps aux --sort=-%mem | head
journalctl -k | grep -i oom
```

I will identify memory-consuming processes, investigate memory leaks, check swap usage, and review application and database configurations.

### 156. A server is reachable by IP but not by domain name. What could be the issue?
Possible causes:
- Incorrect DNS A record.
- DNS propagation issue.
- Incorrect nameservers.
- DNS caching.
- Incorrect virtual host configuration.

I will check:
```bash
dig example.com
dig NS example.com
nslookup example.com
```

### 157. Customers report slow website loading. How will you troubleshoot it?
I will check:
- CPU and memory usage.
- Disk I/O.
- Web server response time.
- PHP-FPM processes.
- MySQL slow queries.
- Network latency.
- Application logs.
- Caching and CDN configuration.

### 158. A server suddenly becomes unreachable. What will you do?
I will first identify whether it is a network issue, server outage, or application issue.

I will check monitoring alerts, ping, routing, cloud console status, firewall rules, and server health. If necessary, I will use out-of-band or console access to investigate.

### 159. How do you troubleshoot a high CPU process?
```bash
top
ps aux --sort=-%cpu | head
```

I will identify the process, investigate its activity, check logs, and take corrective action. I will avoid killing critical processes without understanding their impact.

### 160. A website is showing a database connection error. What will you check?
1. Check MySQL/MariaDB service status.
2. Verify database hostname and port.
3. Verify database username and password.
4. Check database permissions.
5. Check database connection limits.
6. Review application and database logs.

```bash
systemctl status mariadb
ss -lntp | grep 3306
mysql -u USERNAME -p
```

### 161. A website is showing an SSL certificate error. What will you check?
1. Verify certificate expiry.
2. Verify domain name on the certificate.
3. Check certificate chain.
4. Verify web server SSL configuration.
5. Check whether the correct certificate is installed.

```bash
openssl s_client -connect example.com:443 -servername example.com
```

### 162. A customer reports that emails are going to spam. What will you check?
- SPF record.
- DKIM signature.
- DMARC policy and alignment.
- Reverse DNS/PTR.
- Sending IP reputation.
- Email content and sending patterns.
- Mail server logs and delivery responses.

## 12. Customer Support, Ticketing and Communication

### 163. How do you handle a customer complaint?
First, I listen carefully and understand the issue. I acknowledge the problem, investigate it, provide regular updates, and work toward a resolution within the agreed SLA.

### 164. What is SLA?
SLA stands for Service Level Agreement. It defines agreed service standards, including response times, resolution targets, and service availability.

### 165. What is the difference between response time and resolution time?
- Response time: Time taken to acknowledge a customer's ticket.
- Resolution time: Time taken to resolve the reported issue.

### 166. How do you prioritize tickets?
I prioritize based on business impact, urgency, number of affected users, and SLA.

- Critical: Entire server or service outage.
- High: Major website or email service failure.
- Medium: Individual customer service issue.
- Low: General queries or minor configuration requests.

### 167. What is RCA?
RCA stands for Root Cause Analysis. It is the process of identifying the actual reason behind an incident rather than just fixing its symptoms.

### 168. How do you prepare an RCA report?
An RCA report generally includes:
1. Incident summary.
2. Impact.
3. Timeline.
4. Root cause.
5. Resolution steps.
6. Preventive actions.

### 169. How do you handle a ticket when you cannot resolve the issue?
I collect logs, error messages, server details, and troubleshooting results. Then I escalate the ticket to the appropriate team with all relevant information and continue monitoring its progress.

### 170. How do you communicate technical issues to non-technical customers?
I avoid unnecessary technical terminology. I explain the issue in simple language, describe its impact, explain what actions we are taking, and provide regular updates.

### 171. What would you do if multiple critical tickets arrived simultaneously?
I would assess their business impact and urgency, prioritize major outages, follow SLA requirements, and coordinate with the team to ensure all incidents receive attention.

### 172. What is incident management?
Incident management is the process of identifying, recording, prioritizing, investigating, and resolving service disruptions to restore normal operations as quickly as possible.

### 173. What is the difference between an incident and a problem?
- Incident: An event that interrupts or reduces service quality.
- Problem: The underlying cause of one or more incidents.

### 174. What is escalation?
Escalation means transferring an issue to a higher-level technical team or appropriate department when additional expertise or authority is required.

## 13. HR and Experience-Based Interview Questions

### 175. Tell me about yourself.
I have around five years of experience in Linux system administration, web hosting support, and technical customer support.

I have hands-on experience with Linux distributions such as AlmaLinux, CentOS, Ubuntu, and Debian. I have worked with hosting control panels like cPanel, WHM, Plesk, and DirectAdmin, along with Apache, Nginx, PHP, MySQL, DNS, and email services.

I have experience troubleshooting server-side issues, website errors, high server load, email delivery problems, website migrations, and control panel-related issues.

I have also handled customer tickets, investigated technical issues, and provided solutions while maintaining good customer communication.

I am interested in expanding my knowledge in cloud infrastructure, virtualization, and enterprise-level system administration.

### 176. How many years of Linux experience do you have?
I have around five years of hands-on experience in Linux administration and web hosting support.

### 177. What is your experience with cPanel?
I have experience managing cPanel and WHM environments, troubleshooting hosting accounts, managing email services, DNS, databases, SSL certificates, and resolving website-related issues.

### 178. Have you worked with Windows Server?
My primary experience is in Linux administration. I also understand Windows Server fundamentals, including networking, DNS, Active Directory, remote access, and service management. I am comfortable learning and handling Windows administration tasks.

### 179. Have you worked with AWS?
I have knowledge of AWS infrastructure, including EC2, S3, Security Groups, VPC, and CloudWatch. My primary hands-on experience is in Linux and hosting infrastructure, and I am interested in expanding my cloud administration experience.

### 180. Why are you looking for a job change?
I am looking for better career growth and an opportunity to work with a wider range of infrastructure technologies. I would like to improve my skills in enterprise Linux administration, cloud infrastructure, virtualization, and troubleshooting.

### 181. What are your strengths?
My strengths are Linux troubleshooting, server administration, problem-solving, customer support, and the ability to investigate technical issues practically.

### 182. What is your weakness?
Sometimes I find it challenging to explain complex technical concepts theoretically in English. However, I am continuously improving my communication skills, and I am confident in my practical technical knowledge.

### 183. Are you comfortable working rotational shifts in a 24/7 environment?
Yes, I am comfortable working rotational eight-hour shifts in a 24/7 support environment, including weekends and public holidays as per the shift schedule.

### 184. How do you handle pressure during server outages?
I stay calm, identify the impact, prioritize the incident, and start troubleshooting systematically. I also keep the team and customers updated and focus on restoring services as quickly and safely as possible.

### 185. Why should we hire you?
I have around five years of hands-on experience in Linux administration and web hosting support. I have practical experience troubleshooting websites, servers, databases, email services, DNS, and hosting control panels. I am comfortable handling customer tickets, investigating issues, and providing technical solutions. I believe my practical experience and willingness to learn will help me contribute to your infrastructure support team.

### 186. Where do you see yourself in five years?
I want to grow into a senior system administrator or infrastructure engineer role, develop my cloud and virtualization knowledge, and take responsibility for managing complex production infrastructure.

### 187. Are you comfortable working independently and in a team?
Yes. I am comfortable working independently on troubleshooting tasks and collaborating with other teams when an issue requires additional technical support.

## 14. Important Linux Commands – Quick Revision

| Task | Command |
|---|---|
| Check server uptime | `uptime` |
| CPU and RAM | `top` |
| Memory usage | `free -h` |
| Disk usage | `df -h` |
| Inode usage | `df -i` |
| Disk I/O | `iostat -xz 1` |
| Check processes | `ps aux` |
| Check ports | `ss -tulnp` |
| Check routes | `ip route` |
| Check DNS | `dig example.com` |
| Check MX | `dig MX example.com` |
| Check HTTP response | `curl -I https://example.com` |
| Check connectivity | `ping example.com` |
| Check network path | `traceroute example.com` |
| Check Apache | `systemctl status httpd` |
| Check Nginx | `systemctl status nginx` |
| Check MySQL | `systemctl status mariadb` |
| Check Exim | `systemctl status exim` |
| Check logs | `journalctl -xe` |
| Check SSH | `systemctl status sshd` |
| Check PHP | `php -v` |
| Check PHP modules | `php -m` |
| Check mail queue | `exim -bp` |
| Check kernel | `uname -r` |
| Check mounted disks | `lsblk` |

## 15. Important Topics to Prepare Before the Interview

1. Linux administration and troubleshooting.
2. Windows Server and Active Directory basics.
3. cPanel, WHM, Plesk, and DirectAdmin.
4. Apache, Nginx, IIS, and PHP-FPM.
5. Mail server working and troubleshooting.
6. SMTP, IMAP, POP3, Exim, and Postfix.
7. DNS records: A, AAAA, MX, CNAME, TXT, NS, PTR, SOA.
8. Networking: TCP, UDP, routing, NAT, subnetting, and gateways.
9. Important server ports.
10. MySQL, MariaDB, and database troubleshooting.
11. FTP, FTPS, and SFTP.
12. AWS EC2, S3, VPC, Security Groups, and CloudWatch.
13. VMware, KVM, and Proxmox.
14. Shell scripting and automation.
15. Website and server troubleshooting.
16. SLA, ticket management, RCA, and customer communication.
17. 24/7 support and incident management.

## Final Interview Preparation Tips

Focus especially on:

- Linux server administration and troubleshooting.
- Mail server working and email delivery troubleshooting.
- DNS resolution and DNS records.
- Routing, networking, and important ports.
- Apache, Nginx, and PHP-FPM.
- MySQL and MariaDB troubleshooting.
- Website errors such as 403, 404, 500, 502, and 503.
- AWS, virtualization, and cloud infrastructure.
- Customer communication, SLA, and RCA.

**Interview tip:** Practise explaining each answer in simple English and support your answers with practical commands and real-world examples.
