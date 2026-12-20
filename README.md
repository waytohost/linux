\# Linux Systems Engineer L2 \& L3 – Complete Interview Questions and Answers



\## 1. Linux System Administration



\### Q1. What happens during the Linux boot process?



\*\*Answer:\*\*



1\. BIOS/UEFI initializes the hardware.

2\. GRUB loads the Linux kernel.

3\. Kernel initializes hardware and device drivers.

4\. Initramfs provides the temporary root filesystem.

5\. Kernel mounts the actual root filesystem.

6\. Systemd starts as PID 1.

7\. Systemd starts the required services.

8\. The system reaches the default target.



\### Q2. How do you check Linux server performance?



\*\*Answer:\*\*



```bash

uptime

top

htop

free -h

vmstat 1 5

iostat -xz 1 5

sar -u 1 5

```



These commands help identify CPU, memory, disk I/O and load-related issues.



\### Q3. How do you troubleshoot high server load?



\*\*Answer:\*\*



1\. Check load average using `uptime`.

2\. Identify resource-intensive processes using `top`.

3\. Check CPU and memory utilization.

4\. Check disk I/O using `iostat`.

5\. Investigate MySQL processes and queries.

6\. Check Apache/Nginx logs.

7\. Identify the root cause and resolve it.



```bash

uptime

top

free -h

vmstat 1 5

iostat -xz 1 5

ps aux --sort=-%cpu | head

```



\### Q4. What is the difference between RAM and SWAP?



\*\*Answer:\*\*



\- RAM is physical memory used by running applications and processes.

\- SWAP is disk space used as additional virtual memory.

\- When RAM is under pressure, Linux may move less-used memory pages to swap.

\- Excessive swapping can reduce server performance.



\### Q5. What is the OOM Killer?



\*\*Answer:\*\*



OOM stands for Out Of Memory.



When Linux cannot allocate sufficient memory, the kernel may terminate a process to protect system stability.



```bash

dmesg -T | grep -i oom

journalctl -k | grep -i oom

cat /proc/PID/oom\_score

```



\### Q6. What is the difference between D state and Z state?



\*\*Answer:\*\*



\- D state: Uninterruptible sleep, usually waiting for I/O.

\- Z state: Zombie process that has completed execution but whose parent has not collected its exit status.



```bash

ps aux | awk '$8 \~ /D/'

ps aux | awk '$8 \~ /Z/'

```



\### Q7. How do you troubleshoot high disk I/O?



\*\*Answer:\*\*



```bash

iostat -xz 1 10

iotop -oPa

vmstat 1 10

pidstat -d 1 10

```



Investigate database activity, backup jobs, excessive logging and storage latency.



\### Q8. How do you troubleshoot a filesystem running out of space?



\*\*Answer:\*\*



```bash

df -h

df -i

du -sh /\*

du -ah /var | sort -rh | head

find / -type f -size +1G 2>/dev/null

lsof +L1

```



Identify large files, log files, backups and deleted files still held open by running processes.



\### Q9. What is the difference between hard links and soft links?



\*\*Answer:\*\*



\- Hard link points to the same inode as the original file.

\- Soft link points to the original file path.

\- Hard links generally cannot cross filesystems.

\- Soft links can point across filesystems.



\### Q10. What is the difference between load average and CPU utilization?



\*\*Answer:\*\*



CPU utilization indicates how much CPU capacity is being used.



Load average represents processes running or waiting for CPU, along with processes in uninterruptible sleep.



For an 8-core server, a load average of 8 indicates approximately eight runnable tasks on average, but it must be interpreted alongside CPU and I/O metrics.



\### Q11. A Linux server is completely unresponsive. How do you troubleshoot it?



\*\*Answer:\*\*



1\. Check network connectivity.

2\. Try SSH access.

3\. Access the server through the hypervisor or cloud console.

4\. Check CPU, RAM and disk utilization.

5\. Investigate kernel messages.

6\. Check I/O wait and blocked processes.

7\. Investigate OOM events.

8\. Perform a controlled recovery if necessary.



```bash

uptime

free -h

vmstat 1 10

iostat -xz 1 10

dmesg -T | tail -100

journalctl -p err -b

```



\### Q12. How do you identify which process is using a particular port?



\*\*Answer:\*\*



```bash

ss -tulnp

lsof -i :80

netstat -tulnp

```



\### Q13. What is LVM?



\*\*Answer:\*\*



LVM stands for Logical Volume Manager.



It allows flexible management of disk storage by creating logical volumes from physical storage devices.



Main components:



\- PV: Physical Volume.

\- VG: Volume Group.

\- LV: Logical Volume.



```bash

pvcreate /dev/sdb

vgcreate vgdata /dev/sdb

lvcreate -L 10G -n lvdata vgdata

lvextend -r -L +5G /dev/vgdata/lvdata

```



\### Q14. What is the difference between ext4 and XFS?



\*\*Answer:\*\*



\- ext4 is a widely used Linux filesystem with good general-purpose performance.

\- XFS is designed for scalability and high-performance workloads, particularly large files and parallel I/O.

\- Both support journaling.



\### Q15. What is RAID? Explain different RAID levels.



\*\*Answer:\*\*



RAID combines multiple physical disks to improve performance, redundancy or both.



| RAID | Minimum disks | Description |

|---|---:|---|

| RAID 0 | 2 | Striping, no redundancy |

| RAID 1 | 2 | Mirroring |

| RAID 5 | 3 | Single-disk fault tolerance |

| RAID 6 | 4 | Two-disk fault tolerance |

| RAID 10 | 4 | Striping and mirroring |



RAID is not a replacement for backups.



\## 2. cPanel / WHM Administration



\### Q16. What is the difference between cPanel and WHM?



\*\*Answer:\*\*



\- WHM is used for server administration and hosting account management.

\- cPanel is used by individual customers to manage their websites, email accounts, databases and other hosting services.



\### Q17. What are the important cPanel services?



\*\*Answer:\*\*



| Service | Purpose |

|---|---|

| cpsrvd | cPanel/WHM interface |

| httpd | Apache webserver |

| exim | Mail transfer |

| dovecot | IMAP/POP3 |

| named | DNS |

| crond | Scheduled jobs |

| mysqld | MySQL/MariaDB |

| pure-ftpd | FTP |

| lfd | CSF security monitoring |



\### Q18. What are the important cPanel log locations?



\*\*Answer:\*\*



| Log | Location |

|---|---|

| Apache error | `/usr/local/apache/logs/error\_log` |

| Apache access | `/usr/local/apache/domlogs/` |

| cPanel error | `/usr/local/cpanel/logs/error\_log` |

| Exim main | `/var/log/exim\_mainlog` |

| Exim reject | `/var/log/exim\_rejectlog` |

| Dovecot | `/var/log/maillog` |

| MySQL | `/var/lib/mysql/hostname.err` |

| ModSecurity | `/usr/local/apache/logs/modsec\_audit.log` |

| SSH authentication | `/var/log/secure` |



Log paths may differ depending on the operating system and configuration.



\### Q19. How do you restart cPanel services?



\*\*Answer:\*\*



```bash

/scripts/restartsrv\_httpd

/scripts/restartsrv\_exim

/scripts/restartsrv\_mysql

/scripts/restartsrv\_dovecot

/scripts/restartsrv\_cpsrvd

```



\### Q20. A website hosted on cPanel shows a 500 Internal Server Error. How do you troubleshoot it?



\*\*Answer:\*\*



1\. Check Apache error logs.

2\. Verify file and directory permissions.

3\. Check `.htaccess` configuration.

4\. Verify PHP version and extensions.

5\. Check PHP-FPM status.

6\. Review application logs.

7\. Check CloudLinux LVE limits if installed.



```bash

tail -f /usr/local/apache/logs/error\_log

/scripts/restartsrv\_httpd

```



\### Q21. How do you migrate a cPanel account?



\*\*Answer:\*\*



1\. Check source and destination server compatibility.

2\. Verify disk space.

3\. Check PHP versions and extensions.

4\. Generate or transfer the full account backup.

5\. Restore using WHM Transfer Tool or restorepkg.

6\. Verify website files and databases.

7\. Verify email accounts and DNS records.

8\. Check SSL certificates.

9\. Update DNS.

10\. Test the website and email services.



\### Q22. How do you troubleshoot cPanel account resource abuse?



\*\*Answer:\*\*



If CloudLinux is installed, check LVE usage.



```bash

lveinfo --period=1h --user=username

lvectl list-user

```



Investigate:



\- CPU usage.

\- Memory usage.

\- Entry Processes.

\- Number of processes.

\- I/O usage.

\- PHP scripts.

\- Cron jobs.

\- Database queries.



\### Q23. A cPanel server hosts hundreds of accounts, and multiple websites suddenly become unavailable. What do you do?



\*\*Answer:\*\*



First, determine whether the issue affects all accounts or a particular group.



```bash

uptime

free -h

df -h

df -i

ss -s

systemctl status httpd

systemctl status mariadb

```



Investigate Apache, MySQL, DNS, network connectivity, resource exhaustion and recent configuration changes.



Restore the affected services and investigate the root cause.



\## 3. Apache and Nginx



\### Q24. What is the difference between Apache and Nginx?



\*\*Answer:\*\*



| Apache | Nginx |

|---|---|

| Process/thread-based architecture | Event-driven architecture |

| Supports `.htaccess` | Does not support `.htaccess` |

| Flexible configuration | Lightweight and efficient |

| Supports multiple MPMs | Uses event-driven worker architecture |

| Commonly used in traditional hosting | Commonly used as a reverse proxy |



\### Q25. What is Apache MPM?



\*\*Answer:\*\*



MPM stands for Multi-Processing Module.



Apache supports three main MPM types:



\- Prefork: Process-based architecture.

\- Worker: Hybrid process and thread-based architecture.

\- Event: Event-driven architecture, designed to handle persistent connections efficiently.



\### Q26. What is a VirtualHost in Apache?



\*\*Answer:\*\*



VirtualHost allows multiple websites to run on a single server using different domain names or IP addresses.



Example:



```apache

<VirtualHost \*:80>

&#x20;   ServerName example.com

&#x20;   DocumentRoot /var/www/html/example



&#x20;   ErrorLog /var/log/httpd/example\_error.log

&#x20;   CustomLog /var/log/httpd/example\_access.log combined

</VirtualHost>

```



\### Q27. How do you check Apache configuration before restarting?



\*\*Answer:\*\*



```bash

apachectl configtest

httpd -t

```



\### Q28. Apache is consuming 100% CPU. How do you troubleshoot?



\*\*Answer:\*\*



1\. Identify high-CPU Apache processes.

2\. Check access and error logs.

3\. Identify abnormal traffic.

4\. Investigate PHP scripts.

5\. Check database queries.

6\. Review Apache MPM configuration.

7\. Check bot traffic and DDoS activity.

8\. Apply suitable caching, rate limiting and application optimization.



```bash

ps -eo pid,ppid,cmd,%cpu,%mem --sort=-%cpu | head

top -H

tail -f /usr/local/apache/logs/error\_log

```



\### Q29. What is the difference between reverse proxy and forward proxy?



\*\*Answer:\*\*



\- Forward proxy acts on behalf of clients accessing external resources.

\- Reverse proxy acts on behalf of backend servers and receives incoming client requests.



Nginx can act as a reverse proxy in front of Apache, PHP-FPM or Node.js.



\### Q30. How do you troubleshoot Nginx 502 Bad Gateway?



\*\*Answer:\*\*



A 502 error generally means Nginx received an invalid response or could not communicate successfully with its upstream server.



```bash

systemctl status nginx

systemctl status php-fpm

tail -f /var/log/nginx/error.log

ss -lntp

```



Possible causes:



\- PHP-FPM is stopped.

\- Incorrect upstream configuration.

\- Socket permission problems.

\- Backend application failure.

\- Connection problems.



\### Q31. What is the difference between HTTP 500, 502, 503 and 504?



\*\*Answer:\*\*



\- 500: Internal Server Error.

\- 502: Bad Gateway.

\- 503: Service Unavailable.

\- 504: Gateway Timeout.



\### Q32. How would you design a high-traffic web hosting architecture?



\*\*Answer:\*\*



I would separate infrastructure into multiple layers:



1\. DNS and CDN.

2\. Load balancer.

3\. Webserver layer.

4\. Application/PHP-FPM layer.

5\. Database layer.

6\. Redis or Memcached caching.

7\. Shared or distributed storage.

8\. Centralized monitoring and logging.

9\. Backup and disaster recovery.



This improves scalability, availability and fault isolation.



\## 4. PHP and PHP-FPM



\### Q33. What is PHP-FPM?



\*\*Answer:\*\*



PHP-FPM stands for PHP FastCGI Process Manager.



It manages PHP worker processes and handles PHP requests efficiently by communicating with Apache or Nginx through FastCGI.



\### Q34. What is the difference between PHP CLI and PHP-FPM?



\*\*Answer:\*\*



\- PHP CLI executes PHP scripts from the command line.

\- PHP-FPM handles PHP requests from a webserver.



\### Q35. What is the difference between mod\_php and PHP-FPM?



\*\*Answer:\*\*



\- mod\_php runs PHP directly inside Apache.

\- PHP-FPM runs PHP in separate managed processes and communicates through FastCGI.



\### Q36. How do you troubleshoot a PHP website showing a blank page?



\*\*Answer:\*\*



1\. Enable PHP error logging.

2\. Check PHP-FPM logs.

3\. Check Apache/Nginx error logs.

4\. Verify PHP version.

5\. Check installed extensions.

6\. Check file permissions.

7\. Review application logs.



\### Q37. How do you check installed PHP extensions?



\*\*Answer:\*\*



```bash

php -m

php -v

php --ini

```



For cPanel EA-PHP:



```bash

/opt/cpanel/ea-php82/root/usr/bin/php -m

```



\### Q38. What is PHP compilation?



\*\*Answer:\*\*



PHP compilation means building PHP from source code with the required configuration options and extensions.



Typical steps:



1\. Install development dependencies.

2\. Download PHP source.

3\. Configure required options.

4\. Compile using make.

5\. Install PHP.

6\. Configure PHP-FPM and webserver integration.

7\. Verify the installation.



In cPanel environments, EasyApache 4 is generally preferred for managing supported PHP versions and extensions.



\## 5. MySQL / MariaDB Administration



\### Q39. What is the difference between MyISAM and InnoDB?



\*\*Answer:\*\*



| MyISAM | InnoDB |

|---|---|

| No transaction support | Supports transactions |

| No foreign key support | Supports foreign keys |

| Table-level locking | Row-level locking in normal operations |

| No crash recovery comparable to InnoDB | Supports crash recovery |

| Legacy storage engine | Common default storage engine |



InnoDB is generally preferred for modern transactional applications.



\### Q40. What is the InnoDB buffer pool?



\*\*Answer:\*\*



It is a memory area used by InnoDB to cache frequently accessed data and indexes.



It reduces disk I/O and improves database performance.



\### Q41. MySQL is consuming 90% of server RAM. How do you troubleshoot?



\*\*Answer:\*\*



First, check memory usage and database processes.



```bash

free -h

ps aux | grep '\[m]ysqld'

mysqladmin processlist

```



Then inspect:



```sql

SHOW GLOBAL STATUS LIKE 'Threads\_connected';

SHOW VARIABLES LIKE 'max\_connections';

SHOW VARIABLES LIKE 'innodb\_buffer\_pool\_size';

SHOW FULL PROCESSLIST;

```



Investigate buffer pool allocation, per-connection buffers, long-running queries, excessive connections and memory leaks.



\### Q42. MySQL service is not starting. How do you troubleshoot?



\*\*Answer:\*\*



```bash

systemctl status mariadb

journalctl -u mariadb -xe

tail -100 /var/lib/mysql/\*.err

df -h

free -h

```



Check disk space, memory, permissions, configuration errors and InnoDB problems.



\### Q43. How do you identify slow MySQL queries?



\*\*Answer:\*\*



```sql

SHOW FULL PROCESSLIST;

SHOW GLOBAL STATUS;

SHOW VARIABLES LIKE 'slow\_query\_log';

```



Enable slow query logging:



```sql

SET GLOBAL slow\_query\_log = ON;

SET GLOBAL long\_query\_time = 2;

```



\### Q44. What is an InnoDB deadlock?



\*\*Answer:\*\*



A deadlock happens when two or more transactions wait for locks held by each other, creating a circular dependency.



MySQL detects the deadlock and rolls back one transaction.



```sql

SHOW ENGINE INNODB STATUS\\G

```



\### Q45. What is database indexing?



\*\*Answer:\*\*



An index is a data structure that helps MySQL locate records without scanning the entire table.



It improves SELECT performance but requires additional storage and can increase INSERT, UPDATE and DELETE overhead.



```sql

EXPLAIN SELECT \* FROM users WHERE email='test@example.com';

```



\### Q46. What is the difference between MySQL replication and clustering?



\*\*Answer:\*\*



\- Replication copies database changes between servers.

\- Clustering allows multiple nodes to work together for availability and/or scalability.



Examples:



\- MySQL asynchronous replication.

\- MySQL Group Replication.

\- MariaDB Galera Cluster.



\### Q47. How do you troubleshoot MySQL replication lag?



\*\*Answer:\*\*



```sql

SHOW REPLICA STATUS\\G

```



For older MySQL versions:



```sql

SHOW SLAVE STATUS\\G

```



Investigate long-running transactions, slow queries, network latency, replication errors, insufficient resources and disk I/O bottlenecks.



\### Q48. What is the difference between MySQL connection and query?



\*\*Answer:\*\*



A connection represents a client session connected to MySQL.



A query is an SQL statement executed through that connection.



One connection can execute multiple queries.



\### Q49. MySQL crashes every day at the same time. What do you investigate?



\*\*Answer:\*\*



I would correlate the crash time with scheduled jobs.



```bash

journalctl -u mariadb

crontab -l

ls -lah /etc/cron\*

grep -iE 'error|crash|oom|killed' /var/log/messages

```



Investigate backups, scheduled reports, maintenance jobs, OOM events and disk exhaustion.



\## 6. Exim and Mail Server Administration



\### Q50. How does email delivery work?



\*\*Answer:\*\*



1\. Sender submits an email using SMTP.

2\. Exim accepts the message.

3\. Exim performs routing and DNS lookups.

4\. The destination MX record is identified.

5\. Exim connects to the destination SMTP server.

6\. The receiving server accepts, rejects or defers the message.



\### Q51. What is the difference between SMTP, IMAP and POP3?



\*\*Answer:\*\*



| Protocol | Port | Purpose |

|---|---:|---|

| SMTP | 25 | Server-to-server mail transfer |

| SMTP Submission | 587 | Authenticated sending |

| SMTPS | 465 | SMTP over implicit TLS |

| IMAP | 143 | Email synchronization |

| IMAPS | 993 | Secure email synchronization |

| POP3 | 110 | Email retrieval |

| POP3S | 995 | Secure email retrieval |



\### Q52. How do you check the Exim mail queue?



\*\*Answer:\*\*



```bash

exim -bp

exim -bpc

```



\### Q53. How do you identify spam-sending accounts?



\*\*Answer:\*\*



```bash

exim -bp

grep 'cwd=' /var/log/exim\_mainlog

grep 'U=username' /var/log/exim\_mainlog

```



Investigate compromised accounts, PHP scripts, cron jobs, suspicious files and unauthorized SMTP authentication.



\### Q54. What are SPF, DKIM and DMARC?



\*\*Answer:\*\*



\- SPF: Specifies which mail servers are authorized to send emails for a domain.

\- DKIM: Adds a cryptographic signature to outgoing emails.

\- DMARC: Defines how receiving servers should handle messages that fail SPF/DKIM alignment and provides reporting.



\### Q55. An entire server IP is blacklisted due to spam. What do you do?



\*\*Answer:\*\*



1\. Identify the blacklist.

2\. Check Exim mail queue.

3\. Identify the sending account.

4\. Analyze Exim logs.

5\. Check compromised scripts and credentials.

6\. Stop unauthorized email activity.

7\. Clean the compromised application.

8\. Secure credentials.

9\. Verify SPF, DKIM, DMARC and reverse DNS.

10\. Request delisting after remediation.



\### Q56. A customer cannot receive emails. What do you check?



\*\*Answer:\*\*



1\. MX records.

2\. DNS resolution.

3\. Exim and Dovecot status.

4\. Mail queue.

5\. Exim reject logs.

6\. Disk space and inodes.

7\. Firewall ports.

8\. Mail routing configuration.



\## 7. Linux Security and Hardening



\### Q57. What steps do you follow to secure a Linux server?



\*\*Answer:\*\*



1\. Disable direct root SSH login.

2\. Use SSH key authentication.

3\. Configure firewall rules.

4\. Install security updates.

5\. Configure Fail2ban or CSF.

6\. Install malware detection tools.

7\. Disable unused services.

8\. Configure proper file permissions.

9\. Enable audit logging.

10\. Configure regular backups.

11\. Monitor suspicious login attempts.



\### Q58. What is SELinux? Explain its modes.



\*\*Answer:\*\*



SELinux is a Linux security mechanism that enforces mandatory access control policies.



Three modes:



\- Enforcing: Policies are enforced.

\- Permissive: Violations are logged but not blocked.

\- Disabled: SELinux is disabled.



```bash

getenforce

sestatus

setenforce 0

setenforce 1

```



\### Q59. What is the principle of least privilege?



\*\*Answer:\*\*



Users and applications should receive only the minimum permissions necessary to perform their tasks.



\### Q60. How do you identify failed SSH login attempts?



\*\*Answer:\*\*



On RHEL-based systems:



```bash

grep "Failed password" /var/log/secure

lastb

last

```



On Ubuntu/Debian:



```bash

grep "Failed password" /var/log/auth.log

```



\### Q61. How do you perform a Linux security audit?



\*\*Answer:\*\*



I would check:



\- SSH configuration.

\- User and sudo permissions.

\- Open ports.

\- Firewall rules.

\- Running services.

\- OS security patches.

\- SUID/SGID files.

\- Suspicious processes.

\- Authentication logs.

\- File permissions.



```bash

ss -tulnp

lastb

last

getent passwd

find / -perm -4000 -type f 2>/dev/null

systemctl --type=service --state=running

```



\### Q62. A production server is compromised. What is your incident response procedure?



\*\*Answer:\*\*



1\. Identify the security incident.

2\. Assess the scope and impact.

3\. Isolate the affected server if necessary.

4\. Preserve logs and evidence.

5\. Identify the attack vector.

6\. Remove unauthorized access and persistence.

7\. Patch the vulnerability.

8\. Rotate compromised credentials.

9\. Restore from a verified clean backup if required.

10\. Monitor for reinfection.

11\. Document the incident and preventive actions.



\### Q63. How do you check suspicious cron jobs and processes?



\*\*Answer:\*\*



```bash

ps auxf

crontab -l

ls -lah /etc/cron\*

find /tmp -type f -executable

```



Also check individual user crontabs and suspicious systemd services.



\## 8. Virtualization and Cloud Platforms



\### Q64. What is virtualization?



\*\*Answer:\*\*



Virtualization allows multiple virtual machines to run on one physical server using a hypervisor.



\### Q65. Explain KVM, VMware and Proxmox.



\*\*Answer:\*\*



\- KVM: Linux kernel-based virtualization technology.

\- VMware ESXi: Enterprise bare-metal hypervisor.

\- Proxmox: Virtualization management platform supporting KVM and LXC.



\### Q66. What is the difference between Type 1 and Type 2 hypervisors?



\*\*Answer:\*\*



\- Type 1 runs directly on physical hardware.

\- Type 2 runs on top of a host operating system.



Examples:



\- Type 1: VMware ESXi.

\- Type 2: VirtualBox and VMware Workstation.



\### Q67. What is the difference between VPS and a dedicated server?



\*\*Answer:\*\*



\- VPS: A virtual machine with allocated resources on a physical server.

\- Dedicated server: An entire physical server allocated to one customer.



\### Q68. How do you provision a VM?



\*\*Answer:\*\*



1\. Select the operating system.

2\. Allocate CPU and RAM.

3\. Configure storage.

4\. Assign network interface and IP.

5\. Configure hostname.

6\. Install the OS.

7\. Configure SSH and firewall.

8\. Apply security updates.

9\. Configure monitoring and backups.



\### Q69. A VM is experiencing poor performance. How do you troubleshoot?



\*\*Answer:\*\*



Inside the VM:



```bash

top

free -h

vmstat 1 5

iostat -xz 1 5

```



At the hypervisor level, investigate CPU contention, memory overcommitment, ballooning, storage latency and network congestion.



\### Q70. What are the important AWS services for a Linux administrator?



\*\*Answer:\*\*



| AWS service | Purpose |

|---|---|

| EC2 | Virtual servers |

| EBS | Block storage |

| S3 | Object storage |

| VPC | Network isolation |

| Security Groups | Instance-level firewall |

| IAM | Identity and access management |

| CloudWatch | Monitoring and logs |

| Route 53 | DNS management |

| ELB | Load balancing |



\### Q71. What is the difference between Security Groups and Network ACLs?



\*\*Answer:\*\*



\- Security Groups are stateful firewalls attached to network interfaces.

\- Network ACLs are stateless firewalls applied at the subnet level.



\### Q72. An AWS EC2 instance is unreachable. How do you troubleshoot?



\*\*Answer:\*\*



1\. Check instance state.

2\. Check system and instance status checks.

3\. Check Security Group rules.

4\. Check Network ACLs.

5\. Check route tables.

6\. Verify Internet Gateway or NAT configuration.

7\. Check Elastic IP association.

8\. Check OS firewall.

9\. Verify SSH service.

10\. Use console or recovery access if required.



\### Q73. What is the difference between vertical and horizontal scaling?



\*\*Answer:\*\*



\- Vertical scaling: Increase CPU, RAM or storage on an existing server.

\- Horizontal scaling: Add more servers to distribute the workload.



Horizontal scaling is useful for high-availability and distributed application environments.



\## 9. High Availability, Backup and Disaster Recovery



\### Q74. What is High Availability?



\*\*Answer:\*\*



High Availability ensures that services remain accessible even when individual infrastructure components fail.



Common technologies:



\- Load balancers.

\- Keepalived and VRRP.

\- Pacemaker and Corosync.

\- Database replication.

\- Redundant network paths.

\- Replicated storage.



\### Q75. What is the difference between RTO and RPO?



\*\*Answer:\*\*



\- RTO: Maximum acceptable time to restore a service.

\- RPO: Maximum acceptable data loss measured in time.



Example:



RTO = 1 hour.



RPO = 15 minutes.



The service should be restored within one hour, and data loss should not exceed 15 minutes.



\### Q76. How would you design a disaster recovery strategy?



\*\*Answer:\*\*



1\. Regular full and incremental backups.

2\. Offsite backup storage.

3\. Database backup consistency checks.

4\. Backup encryption.

5\. Retention policies.

6\. Separate backup credentials.

7\. Recovery documentation.

8\. Regular disaster recovery testing.

9\. Defined RTO and RPO.

10\. Backup failure monitoring.



\### Q77. What is the difference between backup and snapshot?



\*\*Answer:\*\*



\- Backup is a separate copy of data that can be used for recovery.

\- Snapshot captures the state of a storage volume or system at a particular point in time.



Snapshots are useful for quick recovery but should not be the only backup strategy.



\## 10. Automation and Scripting



\### Q78. How do you automate repetitive server administration tasks?



\*\*Answer:\*\*



I use Bash scripting, cron jobs, Ansible and monitoring integrations.



Examples:



\- Automated backups.

\- Disk utilization alerts.

\- Service availability checks.

\- Log rotation.

\- Security audits.

\- Package updates.

\- Server provisioning.



\### Q79. How do you write a script to monitor disk usage?



\*\*Answer:\*\*



```bash

\#!/bin/bash



THRESHOLD=85



df -P -x tmpfs -x devtmpfs | awk -v threshold="$THRESHOLD" '

NR > 1 {

&#x20;   usage = $5

&#x20;   gsub("%", "", usage)



&#x20;   if (usage >= threshold) {

&#x20;       print "WARNING: Disk usage on " $6 " is " usage "%"

&#x20;   }

}'

```



For production, add logging, alert notifications and suitable filesystem exclusions.



\### Q80. What is Ansible?



\*\*Answer:\*\*



Ansible is an automation and configuration management tool.



It uses SSH to manage Linux systems without requiring a traditional agent on managed nodes.



Common use cases:



\- Package installation.

\- User management.

\- Configuration deployment.

\- Security hardening.

\- Service management.

\- Server provisioning.



\### Q81. What is idempotency in Ansible?



\*\*Answer:\*\*



Idempotency means running the same automation multiple times produces the same desired system state without unnecessary changes.



Example:



```yaml

\- name: Install Apache

&#x20; ansible.builtin.package:

&#x20;   name: httpd

&#x20;   state: present

```



\### Q82. What is the difference between cron and systemd timers?



\*\*Answer:\*\*



\- Cron schedules commands using time-based expressions.

\- Systemd timers schedule and trigger systemd services.



Systemd timers provide integration with service dependencies, logging and systemd management.



\## 11. Monitoring and Performance Engineering



\### Q83. What is proactive server monitoring?



\*\*Answer:\*\*



Proactive monitoring means continuously monitoring server health and identifying potential issues before they affect customers.



Monitor:



\- CPU usage.

\- RAM and swap.

\- Disk space.

\- Inode usage.

\- Network traffic.

\- Service availability.

\- MySQL performance.

\- HTTP response time.

\- SSL expiry.

\- Mail queue.



\### Q84. What is the difference between Zabbix and Icinga?



\*\*Answer:\*\*



Both are infrastructure monitoring platforms.



\- Zabbix provides agent-based and agentless monitoring, templates, dashboards and alerts.

\- Icinga provides infrastructure and service monitoring using plugins, checks and notifications.



\### Q85. How would you design centralized monitoring for 1000 Linux servers?



\*\*Answer:\*\*



I would implement:



1\. Zabbix or Icinga for infrastructure monitoring.

2\. Prometheus and Grafana for metrics and visualization where appropriate.

3\. Centralized logging using ELK or OpenSearch.

4\. Alert notifications.

5\. Standard monitoring templates.

6\. Role-based access.

7\. Escalation policies.

8\. Service-level monitoring.



\### Q86. What is the difference between monitoring, logging and tracing?



\*\*Answer:\*\*



\- Monitoring identifies system health and performance.

\- Logging records events and application activities.

\- Tracing follows requests across multiple application components.



Together, they help identify and troubleshoot production issues.



\### Q87. What are SLA, SLO and SLI?



\*\*Answer:\*\*



\- SLA: Formal service-level agreement with customers.

\- SLO: Internal reliability target.

\- SLI: Actual measured service performance.



Example:



\- SLI: Website availability is 99.95%.

\- SLO: Target availability is 99.9%.

\- SLA: Contractual availability commitment is 99.5%.



\## 12. Real-World L2/L3 Troubleshooting Scenarios



\### Q88. A customer reports that their website is down. What do you do?



\*\*Answer:\*\*



First, verify whether the issue is related to DNS, network connectivity, webserver, PHP, database or the application.



```bash

ping domain.com

dig domain.com

curl -I https://domain.com

curl -v https://domain.com

systemctl status httpd

systemctl status nginx

```



Then check webserver logs, PHP-FPM, database connectivity and server resources.



Once the root cause is identified, resolve it and verify website accessibility.



\### Q89. A server has high load, but CPU usage is only 10%. What could be the reason?



\*\*Answer:\*\*



Possible reasons:



\- High disk I/O wait.

\- Processes in D state.

\- NFS or network storage issues.

\- Storage latency.

\- Kernel-level bottlenecks.



```bash

uptime

top

vmstat 1 5

iostat -xz 1 5

ps aux | awk '$8 \~ /D/'

```



\### Q90. A customer reports that emails are not being received. What do you check?



\*\*Answer:\*\*



1\. Check MX records.

2\. Check DNS resolution.

3\. Verify Exim and Dovecot.

4\. Check the Exim mail queue.

5\. Review reject logs.

6\. Check disk space and inode usage.

7\. Check firewall ports.

8\. Verify mail routing configuration.



\### Q91. Disk usage is 100%, but du reports less usage. Why?



\*\*Answer:\*\*



Deleted files may still be held open by running processes.



```bash

df -h

du -sh /\*

lsof +L1

```



Identify the process holding the deleted file and restart it after assessing the impact.



\### Q92. A website is hacked and sending spam. What do you do?



\*\*Answer:\*\*



1\. Identify the compromised account.

2\. Investigate suspicious PHP files.

3\. Check cron jobs and SSH access.

4\. Review Exim logs.

5\. Stop unauthorized email activity.

6\. Scan using Imunify360 or another malware scanner.

7\. Update vulnerable CMS, themes and plugins.

8\. Reset compromised credentials.

9\. Review file permissions.

10\. Monitor for reinfection.



\### Q93. A website is showing intermittent 504 Gateway Timeout errors. How do you troubleshoot?



\*\*Answer:\*\*



First, identify which layer is timing out.



```bash

tail -f /var/log/nginx/error.log

tail -f /usr/local/apache/logs/error\_log

```



Investigate:



\- PHP-FPM worker saturation.

\- Slow MySQL queries.

\- Application execution time.

\- Upstream connection timeouts.

\- Network latency.

\- External API dependencies.



Resolve the underlying bottleneck before increasing timeout values.



\### Q94. A server has 128 GB RAM, but 120 GB is being used. Is this a problem?



\*\*Answer:\*\*



Not necessarily. Linux uses available memory for caching.



```bash

free -h

vmstat 1 5

ps aux --sort=-%mem | head

```



Investigate available memory, swap activity, application memory consumption and OOM events.



\### Q95. SSH access suddenly stops working. What do you check?



\*\*Answer:\*\*



1\. Check network connectivity.

2\. Check server availability.

3\. Check SSH service status through console access.

4\. Check firewall rules.

5\. Verify SSH port.

6\. Check authentication logs.

7\. Check disk space.

8\. Verify SSH configuration.



```bash

systemctl status sshd

ss -tulnp | grep ssh

journalctl -u sshd

df -h

```



\### Q96. A cPanel migration completed, but websites show database connection errors. What do you check?



\*\*Answer:\*\*



1\. Check database service status.

2\. Verify database and user existence.

3\. Verify database privileges.

4\. Check database passwords.

5\. Check application configuration.

6\. Verify socket versus TCP connection.

7\. Check database version compatibility.

8\. Review database error logs.



```sql

SHOW GRANTS FOR 'username'@'localhost';

```



\### Q97. How do you handle a critical production incident affecting 200 customer websites?



\*\*Answer:\*\*



1\. Declare the incident and assess the impact.

2\. Identify affected infrastructure components.

3\. Notify relevant support and management teams.

4\. Prioritize service restoration.

5\. Preserve logs and evidence.

6\. Apply the safest recovery procedure.

7\. Verify affected websites and services.

8\. Communicate updates to customers.

9\. Perform root cause analysis.

10\. Implement preventive measures.



\### Q98. How do you perform root cause analysis after a major outage?



\*\*Answer:\*\*



I document:



1\. Incident summary.

2\. Timeline of events.

3\. Customer impact.

4\. Technical root cause.

5\. Contributing factors.

6\. Immediate resolution.

7\. Corrective actions.

8\. Preventive actions.

9\. Monitoring improvements.



The objective is to prevent recurrence, not just restart the affected service.



\## 13. L3 Leadership and Communication



\### Q99. What is the difference between L1, L2 and L3 support?



\*\*Answer:\*\*



\- L1: Initial troubleshooting and basic support.

\- L2: Advanced troubleshooting and service administration.

\- L3: Complex troubleshooting, architecture, root cause analysis and permanent solutions.



\### Q100. How do you handle an escalation from an L2 engineer?



\*\*Answer:\*\*



I review the troubleshooting already performed, collect logs and identify what has not been investigated.



Then I:



1\. Reproduce the issue if possible.

2\. Analyze the technical evidence.

3\. Identify the root cause.

4\. Implement a safe resolution.

5\. Explain the solution to the L2 engineer.

6\. Document findings for future reference.



\### Q101. How do you handle multiple critical production incidents simultaneously?



\*\*Answer:\*\*



I prioritize based on:



\- Number of affected customers.

\- Business impact.

\- Service criticality.

\- Security implications.

\- SLA commitments.



I delegate tasks where possible, communicate clearly and focus on restoring critical services first.



\### Q102. How do you explain a complex technical issue to a non-technical customer?



\*\*Answer:\*\*



I avoid unnecessary technical terminology. I explain the issue in simple language, its impact, the corrective action and the expected resolution timeline.



I also provide regular updates until the issue is resolved.



\## 14. HR and General Interview Questions



\### Q103. Tell me about yourself.



\*\*Answer:\*\*



I have around five years of experience in Linux system administration, web hosting support and customer support.



I have hands-on experience with Linux distributions, cPanel/WHM, Apache, Nginx, MySQL/MariaDB, Exim, PHP and server security.



My responsibilities include server monitoring, troubleshooting, website migrations, mail-related issues, performance optimization and customer technical support.



I am comfortable handling server-side issues and working with different hosting technologies. Now I am looking for an opportunity to take on more advanced responsibilities and grow as a Linux Systems Engineer.



\### Q104. Why are you looking for a job change?



\*\*Answer:\*\*



I'm grateful for the opportunities and experience I've gained with my current company. However, I'm looking for better career growth, more challenging technical responsibilities and an opportunity to expand my expertise in Linux system administration, cloud infrastructure and enterprise-level server management.



\### Q105. Why should we hire you?



\*\*Answer:\*\*



I have strong hands-on experience in Linux administration, web hosting, server troubleshooting and customer support.



I can independently investigate server issues, identify root causes and provide practical solutions. I am also familiar with server security, monitoring, migrations and hosting control panels.



I am willing to learn new technologies and take responsibility for maintaining stable and secure production environments.



\### Q106. What are your strengths?



\*\*Answer:\*\*



My strengths are practical troubleshooting, Linux administration, server management, problem-solving and learning new technologies.



I am comfortable investigating technical issues and working towards permanent solutions.



\### Q107. What is your weakness?



\*\*Answer:\*\*



Sometimes I find it difficult to explain complex technical concepts in English, but I am continuously improving my communication skills. I am confident in my hands-on technical knowledge and troubleshooting abilities.



\### Q108. Are you comfortable working in rotational shifts?



\*\*Answer:\*\*



Yes, I am comfortable working in rotational shifts and providing production server support when required.



\### Q109. Where do you see yourself in five years?



\*\*Answer:\*\*



I see myself growing into a senior infrastructure or Linux engineering role, developing advanced expertise in cloud technologies, automation, high availability and enterprise server management.



\### Q110. What is your approach to handling customer complaints?



\*\*Answer:\*\*



First, I understand the customer's issue and assess its impact. Then I investigate the technical problem, provide regular updates and work towards a proper resolution. I also make sure the customer understands the solution.



\## 15. Important Linux Commands – Quick Reference



| Task | Command |

|---|---|

| Check load | `uptime` |

| Check memory | `free -h` |

| Check CPU | `top` |

| Check disk | `df -h` |

| Check inodes | `df -i` |

| Check open ports | `ss -tulnp` |

| Check network connections | `ss -antp` |

| Check service | `systemctl status service` |

| Check service logs | `journalctl -u service` |

| Check failed logins | `lastb` |

| Check cron | `crontab -l` |

| Check DNS | `dig domain.com` |

| Check HTTP headers | `curl -I domain.com` |

| Check Apache config | `apachectl configtest` |

| Check Nginx config | `nginx -t` |

| Check MySQL processes | `mysqladmin processlist` |

| Check mail queue | `exim -bp` |

| Check deleted open files | `lsof +L1` |

| Check disk I/O | `iostat -xz 1 5` |

| Check processes by CPU | `ps aux --sort=-%cpu` |

| Check processes by RAM | `ps aux --sort=-%mem` |



\## 16. Final Interview Preparation Tips



\### For L2



\- Linux administration.

\- cPanel/WHM services and logs.

\- Apache/Nginx troubleshooting.

\- MySQL and Exim.

\- Website and server migrations.

\- Practical troubleshooting commands.



\### For L3



\- Advanced performance troubleshooting.

\- Database optimization and replication.

\- High availability and disaster recovery.

\- Cloud and virtualization architecture.

\- Security incident response.

\- Automation and infrastructure monitoring.

\- Root cause analysis and production incident management.



\*\*Important:\*\* Don't memorize every answer word for word. Understand the commands, troubleshooting sequence and technical reasons behind each solution. Use real examples from your hosting administration experience wherever possible.

