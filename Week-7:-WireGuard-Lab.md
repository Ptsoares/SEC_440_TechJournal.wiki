# Overview/Objectives
The AWS system will be able to: 
* access it's wireguard peer (xubuntu-lan) behind a nat network via ssh and icmp 
* access your LAN web server (or pool) via http 
* The LAN system xubuntu-lan can access HTTP on port 8080 on the AWS ubuntu peer through the Wireguard tunnel 
# Useful Commands and Instructions
Setting up the pub/priv keys: [resource](https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-22-04)  
 
WG Commands [resource](https://www.wireguard.com/quickstart/)
 
Note that the address used here is for the Ubuntulan box, the AWS Ubuntu Peer is a .1 address
```
ip link add dev wg0 type wireguard
ip address add dev wg0 10.0.101.2/24
wg set wg0 listen-port 51900
wg set wg0 private-key [PATH_TO_PRIVATE_KEY]
ip link set up dev wg0
```

Editing the inbound rules in AWS: 

![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/28e0848a-3b64-499d-b411-d7a008613395)

# Issues and Troubleshooting

# Reflection
