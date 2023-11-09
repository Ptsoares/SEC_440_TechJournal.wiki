# Overview

# Useful Commands and Instructions
## Initial Setup (Rocky VM/web01)
Temporarily disable the 2FA on the web server by commenting out the following line in `/etc/pam.d/sshd`: 

![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/61eee6a2-7b7b-4584-988b-bff2df3ee404)

Prerequisite commands to set up SELinux (should be included & enabled by default):
```
sudo yum install policycoreutils policycoreutils-python-utils selinux-policy selinux-policy-targeted libselinux-utils setroubleshoot-server setools setools-console mcstrans
```
Add the following users and then add passwords for each:
```
sudo adduser regularuser
sudo adduser switcheduser
sudo adduser guestuser
sudo adduser restricteduser
sudo passwd regularuser
sudo passwd switcheduser
sudo passwd guestuser
sudo passwd restricteduser
```
 
Examining context types for a file (afternavigating to the directory that hosts the file (alternatively, use the absolute path):

![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/af1cb688-0496-4f96-80cf-5fb2453cdfdf)

# Issues and Troubleshooting

# Questions / Reflection
