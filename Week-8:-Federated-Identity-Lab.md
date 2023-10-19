# Overview

# Useful Commands and Instructions
## Step 1: Create an OAuth “test” app on Github
Under setting in GitHub on your account, find **developer settings** and in this window there will be an OAuth page--create an application, and fill out the fields as shown below. After this has been created, you'll be given a Client ID and you'll need to generate a Client secret (make sure to copy this somewhere safe since you'll need it later): 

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

## Step 4: Create an OAuth “prod” app on Github

## Step 5: Clone and update the Flask app to an AWS EC2 instance - and configure to use the OAuth “Prod” app

# Issues and Troubleshooting

# Reflection