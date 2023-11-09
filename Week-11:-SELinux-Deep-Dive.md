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
adduser regularuser
adduser switcheduser
adduser guestuser
adduser restricteduser
passwd regularuser
passwd switcheduser
passwd guestuser
passwd restricteduser
```
# Issues and Troubleshooting

# Questions / Reflection
