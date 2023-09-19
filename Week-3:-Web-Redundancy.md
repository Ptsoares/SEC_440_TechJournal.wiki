# Overview
The goal of this lab is to configure HAproxy and a failover web server so that we can achieve web redundancy. In order to do this, we need to configure the new OPT network, set up the new web server, utilize load balancing on web01 and web02, and a tool called "keepalived" on the High Availability boxes that have been added to the network, in addition to HAproxy.

Updated Network Map Example (note that this uses defaults and doesn't directly represent my network/assigned IPs): 

![Projecct_2_NetMap](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/32ec73a8-f744-42f4-948a-08e5da80af5c)
 
# Useful Commands and Instructions
### Order of operations:
	
* OPT Network (10.0.6 network, NAT, DNS, VRRP)  

Configuring the OPT network was an extension of the process that was conducted last week and in week one. Since I'd already added the OPT network on the routers and configured VRRP for the OPT network, it was a simple matter of double-checking the configuration, and adding a couple of NAT rules and DNS forwarding rules to the routers before I had the expected connectivity. I also started out the lab with the configuration of the new boxes (Both ha1 and ha2, in addition to the new web server). Both HA boxes required that I use Netplan for network configuration, and the web server was configured almost identically to the primary preexisting web server.

For an example entry in netplan (assuming usage of an Ubuntu terminal), refer to the [NETPLAN Config](https://netplan.readthedocs.io/en/latest/examples/) documentation.

* web02 config (HTTPD, basic config, customize web01 and web02 page) 

The process for standing up the redundant web server was straightforward, primarily allowing HTTP traffic through the firewall (local via Firewalld) and installing and configuring an HTML file within httpd (Apache). This setup process is virtually identical to the process used in the primary web server, however, the IP address used is different, and for the purposes of testing/demonstration, the content reflects the secondary server.

* HAproxy load balance web01 and web02 (curl for testing, ss -tlpn for binding) 

[Using HAproxy Guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-highly-available-haproxy-servers-with-keepalived-and-reserved-ips-on-ubuntu-14-04)

The config files shown [here](https://github.com/Ptsoares/SEC_440_TechJournal/blob/main/Week%203/haproxy.cfg) for the primary server and [here](https://github.com/Ptsoares/SEC_440_TechJournal/blob/main/Week%203/haproxy2.cfg) for the secondary server demonstrate the setup for high availability. Most of this configuration file comes with the default config, and I adjusted the values to run on `tcp` and include the relevant addresses. One "gotcha" that I encountered during configuration was that I needed to include the term `check` at the end of my address lines to ensure that the service was checking the health/status of the address so that the connection wouldn't attempt to reach out to a server that wasn't operational.

* keepalived on ha01 and ha02

[Reference on keepalived](https://www.questioncomputer.com/how-to-install-and-lab-keepalived-on-ubuntu-20-04-and-rocky-linux-8-5/)	 

Once `keepalived` is installed on the device, there are a series of simple configuration steps to ensure that the service remains persistent (ex. remembering to enable the service and checking the integrity of the config file). The `keepalived` config files are available [here](https://github.com/Ptsoares/SEC_440_TechJournal/tree/main/Week%203) for reference.

* Update NAT, etc. to point to haproxy VRRP IP

Within both our primary and secondary routers, it was important that the NAT Destination rule that pointed toward the web servers via the LAN was adjusted to point towards the OPT network so that it utilizes the high availability infrastructure. After VRRP is configured for the OPT network, this destination address will be the virtual IP for the OPT network. Please refer to the firewall configs for this week, found [here](https://github.com/Ptsoares/SEC_440_TechJournal/tree/main/Week%203). Remember that only the description and the destination address should be changed, the source interface, protocol, and port remain unchanged.

Reflection:
This lab was an exercise in patience and not overcomplicating things. I spent considerable time troubleshooting an inability to install specific packages, which was remediated by running `sudo apt update` on the machine before attempting to install tools such as haproxy and keepalived. There were many resources available online, however, some were outdated, and others further complicated the process beyond the context that was expected/necessary for the scope of this project. Consulting with peers and the instructor helped me troubleshoot a couple of roadblocks and testing issues as well. I definitely learned a couple of lessons during this lab, and I have a better understanding of how to use tools such as `sftp` and web proxies. The configuration changes to the routers themselves was actually quite minimal.