# Overview/Objectives
The AWS system will be able to: 
* access it's wireguard peer (xubuntu-lan) behind a nat network via ssh and icmp 
* access your LAN web server (or pool) via http 
* The LAN system xubuntu-lan can access HTTP on port 8080 on the AWS ubuntu peer through the Wireguard tunnel 
# Useful Commands and Instructions
## Setting up AWS Server
Start by configuring an Ubuntu 22.04 server in AWS, using free tier specs and save the private key that's generated for access so it can be utilized for remote access later on. Make sure to record the paramaters for future use (security group, vpc, subnet, dns name, and the keypair).
 
Remember that in order for ssh to operate properly, you must change the permissions of the file:
```
chmod 400 Desktop/labuser.pem
```

When connecting via ssh (on the ubuntulan box to the AWS server), remember to specify the key file:
```
ssh -i [PATH_TO_PRIVATE_KEY] ubuntu@[AWS_SERVER_DNS_ADDRESS]
```
## Initial Setup 

On both the ubuntulan machine and the AWS Ubuntu Peer, update the system and install wireguard:
```
sudo apt-get update
sudo apt-get install wireguard
```
 
Following this installation, the next step is to create keypairs. Below is my reference resource on creating keypairs. 

Setting up the pub/priv keys: [resource](https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-22-04)   
 
Below is the procedure if the resource is broken (Repeat this on both boxes and use different names for the files for differentiation purposes).
 
## Setting up the keypair
Create and save the private key (should be done as root user):
```
wg genkey | sudo tee /etc/wireguard/[PRIVATE_KEY_FILE_NAME].key
sudo chmod go= /etc/wireguard/[PRIVATE_KEY_FILE_NAME].key
```
Create and save the public key:
```
sudo cat /etc/wireguard/[PRIVATE_KEY_FILE_NAME].key | wg pubkey | sudo tee /etc/wireguard/[PUBLIC_KEY_FILE_NAME].key
```

## Wireguard Configuration

On both boxes there are a series of commands to run in order to initialize the VPN tunnel. The resource shown below is for reference purposes, and I've included my specific setup commands as well. 

WG Commands [resource](https://www.wireguard.com/quickstart/) 
 
Run the following on both boxes (Note that the address should be set to **.1** for the AWS Ubuntu server, and **.2** for the Xubuntu-LAN box:
```
ip link add dev wg0 type wireguard
ip address add dev wg0 10.0.101.X/24
wg set private-key [PATH_TO_PRIVATE_KEY]
wg set listen port 51900
ip link set up dev wg0
```

### Configure server as a peer on the other server:
 
**Configure xubuntu-lan as a peer on aws-ubuntu-peer**
```
wg set wg0 peer [XUBUNTULAN_PUBLIC_KEY] allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900
```
**Configure aws-ubuntu-peer as a peer on xubuntu-lan**
```
wg set wg0 peer [AWSUBUNTUPEER_PUBLIC_KEY] allowed-ips 10.0.101.1/32 endpoint [AWSUBUNTUPEER_DNS_ADDRESS]:51900
```

### Editing Inbound Rules on AWS Security Group
Edit the security group that is applied to the AWS Ubuntu Peer and make sure to add a custom UDP rule for port 51900 and allow ICMP. 

Screenshot of edited inbound rules in AWS: 

![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/28e0848a-3b64-499d-b411-d7a008613395)

### Save Configurations on AWS and Xubuntu-LAN
Run the following to save the configurations on each box by saving the current WireGuard config to a config file: 
```
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```

**NOTE** Address is not saved using showconf. Edit both wg0.conf to add Address such that wg0.conf includes the address specification (see the configuration files for this week's lab shown [here](). Note that on the xubuntulan box there's a "PersistentKeepAlive" element specified at a value of 25. 
 
### Starting/Stopping WireGuard and showing status
* Start WireGuard with `wg-quick up wg0`
* Stop WireGuard with `wg-quick down wg0`
* Show WireGuard status with `wg show`

**Note that when editing the config file it's important that WireGuard is turned off, otherwise your changes won't be saved.**

**NOTE**: If the AWS Server is returned to at a later date, the IP address will have changed, and the following must be applied:
* Update the peer address in wg0.conf on xubuntu-lan 
* `wg-quick up wg0` on both systems will re-establish the tunnel 
 
### Connectivity Test 1
 
At this point you should be able to SSH from AWS-Ubuntu to xubuntu-lan (ssh [LAN_USER]@10.0.101.2)

## Configure Apache on AWS-Ubuntu

Install and configure Apache on AWS-Ubuntu and configure it to listen on port 8080.
 
```
apt-get install apache2
sudo nano /var/www/html/index.html
```
Customize the index page to reflect your user. Update `/etc/apache2/ports.conf` to listen on port 8080 instead of 80. Start the service:
```
sudo systemctl start apache2
```
Then install curl if not installed (`apt-get install curl`).
### Connectivity Test 2
Run the following command from your Xubuntu-LAN box:
```
curl http://10.0.101.1:8080
```
You should be able to see your page on AWS-Ubuntu.

## AWS-Ubuntu to web via xubuntu-lan forwarding 

You should be able to curl to the IP serving your pre-existing webserver in the LAN once the forwarding rules are configured.

On the AWS server, include another allowed IP to include the web server subnet (i.e. 10.0.6.0/24) IN ADDITION to the pre-existing IP in the config.

Create "post up" and "post down" rules, similarly to the ones shown in my config [here](https://github.com/Ptsoares/SEC_440_TechJournal/wiki/Week-7:-WireGuard-Lab). MAKE SURE TO CHECK WHAT INTERFACE TO SPECIFY ON EACH BOX.

### Connectivity Test #3
From AWS-Ubuntu you should be able to curl to a web sever inside the SEC-440 network (i.e. the 10.0.6.10 address)

# Issues and Troubleshooting
Most of the issues I faced during this lab were due to typos, config adjustments during up/down sessions of WireGuard, and small oversights in the configuration file syntax. They were all relatively quickly resolved, since the troubleshooting process is well segmented.

# Reflection
This lab expanded upon my understanding of how VPN tunnels work, especially emphasizing how cloud resources are accessed from within a local network, and why keypairs make secure connectivity especially convenient (when they work as expected).