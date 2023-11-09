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
 
### Using `restorecon` to restore default SELinux security contexts
 
https://man7.org/linux/man-pages/man8/restorecon.8.html  

https://www.oreilly.com/library/view/centos-quick-start/9781789344875/cc8fda7a-4bd6-4f67-9bc9-6abbc65e9c3a.xhtml#:~:text=Using%20the%20restorecon%20command%20is,set%20in%20the%20SELinux%20policy.

### Setting up Userdir with machines using SELinux
 
https://dev.to/mvinhas/how-to-apache-userdir-with-selinux-installed-2afk

Inside the `/etc/httpd/conf.d/userdir.conf` file, change `disabled` to `enabled` on the first circled line shown below, and uncomment the second circled line so it looks like the following: 
 
![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/f3548e9f-f81f-4d52-939a-9002d0dcd0db)
 
Restart Apache.

Changing folder permissions (need to go in as the user and create the `public_html` dir and `index.html` file before running these commands) and adjusting SELinux: 
 
![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/25d92edc-0756-4a23-a381-fefcf6c0da5c)
 
NOTE: Run the following command instead of `chcon` for the changes to be persistent (survive a reboot)

![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/1ca36dec-5984-45a3-86fe-2ab469af9728)

# Issues and Troubleshooting

# Questions / Reflection
