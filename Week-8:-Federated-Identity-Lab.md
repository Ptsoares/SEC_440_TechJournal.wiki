# Overview
The goal of this lab is to configure OAuth both locally and on a remote machine--in this context, I used the Ubuntu WAN machine and an Amazon EC2 instance to achieve this goal. The web server element for this lab was configured using Flask, a python-based service. My lab process is outlined below, with links to resources/documentation available below. Please also note the accompanying configuration files, which are located in the "Week 8" folder within the code repository.

Helpful resources and references:
 
[Python reference](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example)--note that this was modified to meet our needs. 
 
[OAuth2 Overview](https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2) 
 
[OAuth2 RFC](https://tools.ietf.org/html/rfc6749) 

# Useful Commands and Instructions
## Step 1: Create an OAuth “test” app on GitHub
Under setting in GitHub on your account, find **developer settings**, and in this window, there will be an OAuth page--create an application, and fill out the fields as shown below. After this has been created, you'll be given a Client ID and you'll need to generate a Client secret (make sure to copy this somewhere safe since you'll need it later): 

![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/757cbada-da4b-45a0-a1ce-fd149363c8a6)

## Step 2: Configure a Flask webapp on xubuntu-wan that uses the Github OAuth “Test” app
Install prerequisites/dependencies:
```
apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
apt install python3.10-venv
```
Install the virtual environment package:
```
pip3 install virtualenvwrapper
```

```
mkdir oauthlab
```
Create a json file:
```
creds.json
```
Format it as follows:

![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/9f40a2e2-7a36-4cbc-8606-157c70bb7200)
 
In the same directory, create a file called `webapp.py`. See my example in the [Week 8](https://github.com/Ptsoares/SEC_440_TechJournal/tree/main/Week%208) folder.
## Step 3: Monitor the OAuth process using Firefox Developer mode
When browsing to the loopback address at port 5000, you can examine the "network" tab in developer mode and see the communications. In the request parameters, you'll see authentication information, so it's important not to demonstrate an example of this! 

## Step 4: Create an OAuth “prod” app on Github
Now it's time to set up OAuth with our EC2. This will apply the concept we just got working locally. In this case I created an Ubuntu 22.04 EC2 instance that will be hosting the Python file and the `creds.json` file necessary for the GitHub OAuth to work properly.

## Step 5: Clone and update the Flask app to an AWS EC2 instance - and configure it to use the OAuth “Prod” app
I copied my [webapp.py]() file over to the new VM, in addition to the creds.json file (updated to reflect the new GitHub OAuth I created for the EC2 instance). Please note that the `webapp.py` file was updated with the following changes:
 
![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/3e34764a-74ad-4d37-b62a-88af0272bc0f)
 
The following were the settings for the new OAuth configured for the EC2 instance: 

![image](https://github.com/Ptsoares/SEC_440_TechJournal/assets/71037439/ddfd770a-e1c3-4f1a-b503-d0e330cfb868)
 
# Issues and Troubleshooting
The initial issue I faced in this lab involved installing packages on the WAN box--since the device wasn't running any other services, a fresh VM fixed the issue. It appeared that the `source.list` file was corrupted, and after a couple of reversion attempts it became more prudent to take this approach. The next stumbling block was using the incorrect username when attempting to access the EC2 instance--since I didn't have the username set as `ubuntu` and instead was attempting to log in with `ec2-user` I was getting a "Permission denied (Public Key)" error. Once I identified the error, it was a quick fix.
# Reflection
This lab as a whole was a good learning experience for me since it introduced me to new content and elaborated on established concepts and tools (ex. I hadn't used GitHub's OAuth before, but I've worked with Python, and backends somewhat similar to Flask). Integrating the AWS EC2 added an additional layer of complexity that was manageable, and proved to still be a sticking point for me, but I was eventually able to overcome the troubleshooting issue associated with key-based SSH.