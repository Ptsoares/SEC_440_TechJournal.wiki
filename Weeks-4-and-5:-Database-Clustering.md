# Overview
- Database clustering (Week 4)
- Tiered web application (Week 5)
## Objectives
- setup keepalived for failover
- add addresses on HAproxy in addition to keepalived
- Utilize Galera to set up replication (data clustering)
> set the backup to "read-only" 

> Have web servers point to the HAproxy virtual IP that sends out to the backend servers 
 
# Useful Commands and Instructions
Step one in the lab was to set the database server interfaces to the LAN, then update the netplan config file on each database, change the default user's password, and add another user (on each database). 
 

# Issues and Troubleshooting
Initially I was having issues connecting via hostname from my databases, however, once I added the virtual IPs to the DNS forwarding rules on VyOS, i was able to reach out to the internet via hostname instead of just IP.
# 
