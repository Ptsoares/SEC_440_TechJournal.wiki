# Week 1
## Overview

Anticipated network map (pulled from lab instructions): 

![NetworkMap_SEC440](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/b16f1656-bcbe-46fa-8262-c9228306d941)

The goal of week 1 is to begin setting up the Ubuntu boxes and ensure they can route through the firewalls and out to the internet -- at this time no firewall rules are necessary. VyOS configs should be saved for reference during this process. Additionally, get port forwarding set up and finally, install 2fa on web01. The network itself should be configured to look similar to the example network map above, keeping in consideration that each student has been assigned a specific IP for accessing the WAN or "internet".
## Useful Commands and Instructions
* Step 1 was to power on all boxes and change default account passwords--VM interfaces were set, and this then allows for basic networking to start now that the "physical" layer has been addressed. New privileged users were added on the three Linux boxes to mitigate using the root account when not necessary. Hostnames were adjusted to reflect system purposes, and interfaces were set and labelled on both firewalls according to the network assignments. 

DNS forwarding and NAT were applied to fw01, and the web01 host firewall was updated to allow Apache once the server is upright.  

At this point, I am able to reach out to the internet from my LAN.

### Setting up 2-factor on web01: 

Here's the resource I used for setting up 2FA for web01: [How to Install Google Authenticator on CentOS](https://utho.com/docs/tutorial/how-to-install-google-authenticator-on-centos/) 
 
The steps below outline the process I followed to actually get the 2FA working on my device (note that I actually ssh'd into my web01 box from a ubuntu VM so that I could scan the  QR code later when setting up 2FA, which I recommend):
 
Add the EPEL repository:
```
yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
```
Install Google Authenticator:
```
yum install -y google-authenticator pam-devel -y
```
Follow the prompts and "yes" the defaults. By running `google-authenticator`, you should be provided with a QR code, which you'll scan with the device (ex. a mobile phone using Google Authenticator) that will act as the 2-factor device. You'll also be provided with emergency codes, which you should store somewhere safe.
 
Next, configure the pam.d file:
```
vim /etc/pam.d/sshd
```
Within this file, append the following to the bottom of the file:
```
auth required pam_google_authenticator.so
```
Now enter into the sshd_config file:
```
vim /etc/pam.d/sshd
```
Inside of this file, uncomment the line that says:
```
#ChallengeResponseAuthentication no
```
And change the `no` to a `yes`. Restart ssh with:
```
service sshd restart
``` 
The next time you SSH into the web01 box, you should be prompted to enter your password, and then the two-factor code!
### Disable Root SSH on web01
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

Running the following command on VyOS provided me with the configuration commands which have been added to my code repository as a backup. Transferring them from the firewall was a matter of using sftp to get the config onto another machine where they were then added to the repository (and redacted).
```
show configuration commands > [FILENAME].txt
```

[SFTP Resource](https://www.digitalocean.com/community/tutorials/how-to-use-sftp-to-securely-transfer-files-with-a-remote-server)

## Issues and Troubleshooting, Reflection
While I didn't hit too many configuration issues, it was more difficult than I'd initially planned to get back into using VyOS syntax and manage network configuration. A few short Google searches and review of earlier documentation, along with some quick questions of my peers gave me the insight I needed to head in the right direction. Setting up two-factor authentication ended up being more straightforward than I'd planned, and most of the config files required few substantial changes. Most of my time was spent covering the basic security practices such as changing default passwords and adding new user accounts to machines once they were networked. 

***

# Week 2
## Overview
The goal of week 2 was to get VRRP established and test effectiveness by shutting down the primary firewall while maintaining operability--this lead to configuring VRRP on both firewalls, changing the default gateways on dependent boxes, and adding the virtual IPs. The secondary firewall configs used very similar (almost identical) configurations to the primary firewall, paying close attention to IPs.
## Useful Commands and Instructions
The main instructions for this week were to configure VRRP. Once the virtual IPs were established, I went through each box on the LAN and WAN and changed the default gateway to the virtual IP for that firewall interface, and added the other two IP addresses to the DNS server IPs, so that there were three IPs in total (both firewall IPs and the virtual IP from VRRP).
### Configuring VRRP 
 
The following is an example setup that configures VRRP for the machines. The key with the VRRP setup is to ensure you set the proper interfaces and remain consistent with your group names. Please reference the [firewall configs](https://github.com/Ptsoares/SEC_440_TechJournal/blob/main/Project_1_fw01.txt) for a better applied example.
```
set high-availability vrrp group [GROUP_NAME] vrid [ID_NUM]
```
```
set high-availability vrrp group [GROUP_NAME] interface eth[NUM]
```
```
set high-availability vrrp group [GROUP_NAME] address [VIRTUAL_IP]
```
```
set high-availability vrrp group [GROUP_NAME] priority [NUM]
``` 
Please note that the priority number must be an integer from 1-255, with 100 being the default, and 1 being lowest priority. 
 
Finally, here is a [Reference (VyOS Documentation)](https://docs.vyos.io/en/latest/configuration/highavailability/index.html) that I used when configuring my firewall if further examples/options are helpful.
 
Ensure that the groups and vrids are consistent between both redundant machines. Additionally, ensure that the priorities are different, so that there's a set master and backup.
## Issues and Troubleshooting
During this process my biggest troubleshooting situation was remembering which interfaces to use, how to delete entries in VyOS after they've been committed (to correct errors), and using the virtual IPs for testing purposes so that I could prove the firewall redundancy was working as expected.
## Reflection
For the second week of this lab, I felt a lot more confident than during week 1. I was able to troubleshoot some minor issues such as misconfigured firewall settings and typos on IP addresses with minimal trouble. I got my test tasks completed in a timely and efficient manner, and the network configurations were logical, although somewhat tedious at times. Documentation was straightforward and abundant, and I feel confident I could reproduce this work in an even more efficient manner moving forward. My biggest takeaway from this lab has been that with enough patience and careful attention to detail, configuring firewalls and virtual addresses can be logical.