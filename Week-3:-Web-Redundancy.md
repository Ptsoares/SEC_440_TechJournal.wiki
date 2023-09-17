# Overview
The goal of this lab is to configure HAproxy and a failover web server so that we can achieve web redundancy. In order to do this, we need to configure the new OPT network, set up the new web server, utilize load balancing on web01 and web02, and a tool called "keepalived" on the High Availability boxes that have been added to the network.

Updated Network Map Example (note that this uses defaults and doesn't directly represent my network/assigned IPs): 

![Projecct_2_NetMap](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/32ec73a8-f744-42f4-948a-08e5da80af5c)
 
# Useful Commands and Instructions
### Order of operations:
	
OPT Network (10.0.6 network, NAT, DNS, VRRP)  

web02 config (HTTPD, basic config, customize web01 and web02 page) 

HAproxy	load balance web01 and web02 (curl for testing, ss -tlpn for binding) 

[Using HAproxy Guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-highly-available-haproxy-servers-with-keepalived-and-reserved-ips-on-ubuntu-14-04)

keepalived on ha01 and ha02

[Reference on keepalived](https://www.questioncomputer.com/how-to-install-and-lab-keepalived-on-ubuntu-20-04-and-rocky-linux-8-5/)	 

Update NAT, etc. to point to haproxy VRRP IP

NETPLAN Config: https://netplan.readthedocs.io/en/latest/examples/
