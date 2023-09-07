# Week 1
## Overview

Anticipated network map (pulled from lab instructions): 

![NetworkMap_SEC440](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/b16f1656-bcbe-46fa-8262-c9228306d941)

The goal of week 1 is to begin setting up the Ubuntu boxes and ensure they can route through the firewalls and out to the internet -- at this time no firewall rules are necessary. VyOS configs should be saved for reference during this process. Additionally, get port forwarding set up and finally, install 2fa on web01. The network itself should be configured to look similar to the example network map above, keeping in consideration that each student has been assigned a specific IP for accessing the WAN or "internet".
## Useful Commands and Instructions
* Step 1 was to power on all boxes and change default account passwords--VM interfaces were set, and this then allows for basic networking to start now that the "physical" layer has been addressed. New privileged users were added on the three Linux boxes to mitigate using the root account when not necessary. Hostnames were adjusted to reflect system purposes, and interfaces were set and labelled on both firewalls according to the network assignments. 

DNS forwarding and NAT were applied to fw01, and the web01 host firewall was updated to allow Apache once the server is upright.  

At this point, I am able to reach out to the internet from my LAN.

Here's the resource I used for setting up 2FA for web01: [How to Install Google Authenticator on CentOS](https://utho.com/docs/tutorial/how-to-install-google-authenticator-on-centos/)

The next step was to disable root ssh on web01--this involved setting the following within the `/etc/ssh/sshd_config` file: 
```
PermitRootLogin no
``` 
In my config file, this line was commented out and set to "yes", so I uncommented the line and set the value to `no`.

Next step is to set up port forwarding for the WAN interface so that ssh and http are sent to web01. This involved configuring nat destination rules for port 80 and 22.

In order to export firewall commands from VyOS, I ran the following command to "clean up" the output: 

```
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```
TBC
## Issues and Troubleshooting

## Reflection

***

# Week 2
## Overview

## Useful Commands and Instructions

## Issues and Troubleshooting

## Reflection
