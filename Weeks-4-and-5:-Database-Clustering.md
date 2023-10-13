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
 
Next step is to install MariaDB:
```
sudo apt install mariadb-server
```
This already has the `galera-4` package, so it doesn't need to be installed. 
 
Please see the config file in the week 4 folder for the Galera cluster config, shown [here](https://github.com/Ptsoares/SEC_440_TechJournal/tree/main/Week%204)  
 
The documentation I referenced when setting up Galera can be found [here](https://www.linuxbabe.com/mariadb/galera-cluster-ubuntu)
 
These configs preexist once MariaDB is installed on the boxes, and are located at `/etc/mysql/mariadb.conf.d/60-galera.cnf` 
 
**KEY NOTE**: It is CRITICAL that there aren't any binds set to the loopback address (127.0.0.1). Within the `mariadb.conf.d` directory, run the following command to look for anywhere that the loopback is referenced as a bind, and comment out the reference to avoid conflicts:
```
grep -H 127.0.0.1 ./*
```

Keep in mind that the node name and node address should be DIFFERENT on each server, but the cluster name should be the SAME on each server. Make sure to list each of the addresses on each server as well. 

In order to start the cluster, you will need to run `sudo systemctl stop mariadb` and then `sudo galera_new_cluster` on the "seed" node **ONLY**. The other nodes simply need to run a `sudo systemctl restart mariadb` and assuming the configs are correct, they will join the seed node in the cluster. 
 
## Verification
 
To verify that the cluster is up and running, enter `sudo mysql -u root` into the terminal and it will enter you into MariaDB. You'll be prompted to authenticate with your Ubuntu user. Since we haven't set the root password for the database, let's do that now too. Run the following:
```
sudo mariadb-secure-installation
```
From here, you'll want to allow unix_socket authentication, and then you can change the root password. Remove the anonymous user, allow remote SSH (this depends on the context), don't remove the test database, and reload the privilege tables. 
 
Next, you can test that the changes were applied effectively by running `sudo mysql -u root -p` where you'll verify with your Ubuntu account and then login to root using the newly set password. This should work on the other servers in the cluster (and it's also a good verification that the cluster is working as expected). 
 
## Load Balancing with HAproxy
Now that we have the cluster set up, it's important to set up load balancing with HAproxy--since there are already two HAproxy servers, this is a simple matter of updating the configuration files and restarting the HAproxy service. The updated config files can be located [here](https://github.com/Ptsoares/SEC_440_TechJournal/tree/main/Week%204) for reference. Once you've updated and saved each of the config files, make sure to restart the service to apply changes with `sudo systemctl restart haproxy`.
**Make sure to set the port to 3306 in HAproxy and add new frontend and backend sections on the HAproxy servers.**

# Issues and Troubleshooting
Initially I was having issues connecting via hostname from my databases, however, once I added the virtual IPs to the DNS forwarding rules on VyOS, i was able to reach out to the internet via hostname instead of just IP.
# Database Clustering 
 
The goal of the second part of this lab is to set up a redundant web application. For this project, I have chosen to configure Django for my backend. 
 
The steps below will walk through the setup and configuration. 
# Useful Commands and Instructions  
 
[This](https://www.digitalocean.com/community/tutorials/how-to-use-mariadb-with-your-django-application-on-centos-7) is the documentation I referenced for this portion of the project.
## Creating and Testing a New Database
On u1, start by signing into your mysql/mariadb database:
```
mysql -u root -p
```
Once in the monitor, we first want to create a database:
```
CREATE DATABASE [DB_NAME] CHARACTER SET UTF8;
```
Next, we're going to create a database user (in this case I'm creating a remote user with wildcard access):
```
CREATE USER '[NEW_USER]'@'%' IDENTIFIED BY '[PASSWD]';
```
Change the privileges for access:
```
GRANT ALL PRIVILEGES ON [DB_NAME].* TO [NEW_USER]@'%';
```
Flush the changes to make them available immediately:
```
FLUSH PRIVILEGES;
```
Finally, `exit` out and test connectivity through the haproxy box (Attempt a remote login using the new user). To do this, start by installing the `mariadb-client` on one of the haproxy boxes and run the following command:
```
sudo apt install mariadb-client
```
And then test the command with:
```
mysql -h [DB_ADDRESS] -u [REMOTE_USER] -p [DB_NAME]
```
If you are prompted to enter a password and then see `MariaDB [DB_NAME]>` your test is sucessful. 
 
Repeat this process from one of the web servers to ensure proper remote connection. Note that on the CentOS based machine/web server, simply install `mysql` and that will be the equivalent of having the `mariadb-client` on Ubuntu. 

## Using PHP to create a web page that accesses the database
In order to access the database that we created, we must create PHP and HTML files that allow users of the webserver to access database content. The general process for this was to configure and test web01 before copying over the same files onto web02 and repeating the test, then ensuring that the content was accessible regardless of if one of the web servers, databases, load balancers, or routers was down.
### Setting up basic PHP content on web01
Install and configure dependencies (note that the last command must be run as root):
```
sudo yum install php php-mysql
sudo systemctl restart httpd.service
setsebool -P httpd_can_network_connect_db on
```
Test that PHP is working as intended by adding a file in `/var/www/html` called `info.php` that has the following content:
```
<?php
phpinfo();
?>
```
Restart apache, and then browse to the web server with `/info.php` appended to the address. You should see a PHP webpage with specifications of your server. 
### Creating a MySQL Database
Login to the database:
```
mysql -u root -p
```
Show existing databases, and then create a new database, verify new DB was created:
```
SHOW DATABASES;
CREATE DATABASE [DB_NAME];
SHOW DATABASES;
```
Enter the new database:
```
USE [DB_NAME];
```
Then, use the `CREATE TABLE` command to create a table within the database. The following is an example from the lab for reference purposes:
```
CREATE TABLE cats
(
  id              INT unsigned NOT NULL AUTO_INCREMENT, # Unique ID for the record
  name            VARCHAR(150) NOT NULL,                # Name of the cat
  owner           VARCHAR(150) NOT NULL,                # Owner of the cat
  birth           DATE NOT NULL,                        # Birthday of the cat
  PRIMARY KEY     (id)                                  # Make the id the primary key
);
```
Here are some additional references:
* [Data Types](http://dev.mysql.com/doc/refman/5.7/en/data-types.html)
* [Primary Keys](http://dev.mysql.com/doc/refman/5.7/en/optimizing-primary-keys.html)
* [Comments](http://dev.mysql.com/doc/refman/5.7/en/comments.html)

Use the `SHOW TABLES` and the `DESCRIBE` command to verify proper table creation and format:
```
SHOW TABLES;
DESCRIBE [TABLE_NAME];
```
If you decide to/need to insert more values: [Reference](http://dev.mysql.com/doc/refman/5.7/en/insert.html)
 
Exit MySQL. 
 
From here, you're going to need to create a HTML and a PHP file that will communicate with one another in order to serve information from the database. Please see my example files [here](https://github.com/Ptsoares/SEC_440_TechJournal/tree/main/Week%204) for reference. Note that I've changed out sensitive information with variables, so make sure to update them as needed. 
 
Once the files have been created, attempt to browse to the `[WEB_SERVER]/[FILE].html` page-you should be able to access the prompt, and request and receive data. If you cannot, there are some built-in error handling elements within my PHP file. Uncomment them to see if the query is being handled as expected, and if you see an output that's only a number, that means you have a syntax error in that line of your PHP file. 

### Creating a redundant web02 page to act as failover
I sent the PHP and HTML files from web01 to web02 using `rsync`. The command below was executed from the local directory where the files we wanted to transfer to web02 were stored in web01, make note of this!
```
rsync -a [FILE_NAME] [WEB02_USER]@[WEB02_IP]:/var/www/html
``` 

[rsync reference](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories) 

Once the files were in the proper location on web02, I ensured that the dependencies were installed (apache, mysql), and then ensured that selinux wasn't blocking database connection, by running the following command (must be run as root):
```
setsebool -P httpd_can_network_connect_db on
```

After restarting Apache, it was time to test connectivity. When browsing directly to the IP of web02 (from the LAN box), I was able to interact with the web server just like how web01 is behaving. To further test this theory, I shut down web01 and attempted to access the page through the virtual IP (10.0.6.10) and I still had access from the LAN box. I then attempted to connect from the WAN, using the virtual IP and the literal router IP, and both provided the expected access. This left testing the redundancy from outside the router, and shutting down a router, load balancer, database, and web server. Thankfully, everything remained operational, meaning that there's redundancy established on each of the connection points!

***

> **Please note** that the following section involves configuring Django (instead of just using PHP). I completed that configuration on an Ubuntu box, however, I was unable to complete the configuration on a CentOS 7 box due to version conflicts. The information found below should therefore be taken as such (i.e. limited to Ubuntu), and is not in scope for this project compared to the documentation shown above. The reflection at the end of this project page is accurate.

***

## Install Django within a Virtual Environment (Scrapped, changed course, however, works for the most part)
On your WEB SERVER, install the python virtual environment (note that you may need to install `pip`): 
```
sudo pip install virtualenv
```
From here, create a directory to hold the django project:
```
mkdir ~/[PROJECT_DIR]
```
```
cd ~/[PROJECT_DIR]
```
Now, create a virtual environment to store the project's python requirements with:
```
virtualenv [django_project_env]
``` 
Let's activate the virtual environment:
```
source [django_project_env]/bin/activate
``` 
Your prompt should change to look something like this:
![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/a68d647d-7d38-42e4-be31-7a7850522dee) 
 
Once the virtual environment is active, install django with pip (note that a potential dependency to install `mysqlclient` is to run `sudo apt install pkg-config`,`pip install wheel`, and `sudo apt install libmysqlclient-dev default-libmysqlclient-dev` first:
```
pip install django mysqlclient
```
Now we can start a django project within our project directory. This will create a subdirectory with the same name that holds the code and create a management script:
```
django-admin startproject [DIR_NAME] .
```
## Configuring the Django Database Settings
Open the config file:
```
sudo vim ~/[DIR_NAME]/[DIR_NAME]/settings.py
```
Near the bottom there's a `DATABASES` section that must be updated to reflect MariaDB as the database instead of SQLite. The updated configuration file can be found [here](). Below is also a screenshot of the updated portion of the config file: 
 
![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/7b6fd419-42dd-499d-912c-fc6b7687c984)

## Migrate the Database and Test your Project
The following will set up the initial database structure. If not already, `cd` into the project directory before running the following:
```
sudo python3 manage.py makemigrations
sudo python3 manage.py migrate
``` 
 
**Note that due to an error in the `makemigrations` command, I changed the host variable within the settings file to reflect `localhost` instead of `%`** 
 
After creating the database structure, create an administrative account:
```
sudo python3 manage.py createsuperuser
``` 
You'll be prompted to enter a username (blank defaults to "root"), email (can bypass with "Enter") and a password (must be at least eight characters). You should see the message "Superuser created successfully". 
 
Set up the Django development server:
```
sudo python3 manage.py runserver 0.0.0.0:8000
```
Now, browse to the Server IP (server node IP) and port 8000 to reach the default Django root page:
```
http://[SERVER_IP]:8000
```
Host was disallowed, which means that the address(es) needed to be added to the ALLOWED_HOSTS section. 
 
Return to the settings file and location the section titled ALLOWED_HOSTS and add the server node IPs, following the standard config format. From here, re-run the `makemigrations` and `migrate` commands before running the `runserver` command again. You should be able to browse successfully, and see the following page: 
 
![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/8034683b-08b5-4ff6-8fd5-a5f1dd5fb79f) 
  
Add `/admin` to the URL to see the login prompt. Once logging in, your page should look like this:
 
![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/74d768f9-c26c-4aa3-adc9-2ac9fc14c8de)

# Reflection
This lab was perhaps the largest test of patience, troubleshooting, and perseverance in the cyber security program for me to date. I ended up going through four separate project iterations, beginning with Django, trying WordPress, returning to Django, and finally settling on PHP. There were numerous stuck points associated with version conflicts, out-of-date VMs, permissions issues, typos, general oversights, and conceptual misunderstandings that resulted in a drawn-out process I hope not to repeat. Fortunately, I managed to arrive at a working conclusion and I've learned many things along the way. I appreciate all of the patience, support, and flexibility offered by my peers, professor, and myself. This exercise is a lesson in why security shortcuts are often taken, and it's apparent that in order to avoid them, we must all approach configuration with great intention and particularity. 

