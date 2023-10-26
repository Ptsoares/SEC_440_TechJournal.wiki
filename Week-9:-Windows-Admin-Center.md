# Overview
This week introduces three new VMs to work with, ad01, fs01, and wks01, which are Windows servers and Windows workstations. The goal of this lab is to implement Windows Admin Center, which is an extensible platform.

# Useful Commands and Troubleshooting
The early steps of this lab entail configuring the new machines--this means networking each of the devices, creating a new domain and domain joining the other devices. Once this is done, you can configure DHCP and create named domain users (one admin user and one regular user). Steps to complete this process can be found in the "SYS-255" tech journal, which discusses domain creation, DHCP configuration, and other Windows Server Manager concepts.

The key element of this lab is to set up and use Windows Admin Center, so that will be the focus of this section:

I was having issues using Internet Explorer to install Chrome on fs01, if you're having the same issue, run the following command in PowerShell that will populate a text file with the PowerShell command needed to install Chrome through PowerShell.
```
Invoke-WebRequest -Uri "https://pastebin.com/raw/xfyXFqaN" -OutFile filename.txt
```
Copy this command and run it in PowerShell as an admin, and you'll have Chrome on the device. Here's the raw data from that URL if you'd rather do it yourself:
```
$LocalTempDir = $env:TEMP; $ChromeInstaller = "ChromeInstaller.exe"; (new-object System.Net.WebClient).DownloadFile('http://dl.google.com/chrome/install/375.126/chrome_installer.exe', "$LocalTempDir\$ChromeInstaller"); & "$LocalTempDir\$ChromeInstaller" /silent /install; $Process2Monitor = "ChromeInstaller"; Do { $ProcessesFound = Get-Process | ?{$Process2Monitor -contains $_.Name} | Select-Object -ExpandProperty Name; If ($ProcessesFound) { "Still running: $($ProcessesFound -join ', ')" | Write-Host; Start-Sleep -Seconds 2 } else { rm "$LocalTempDir\$ChromeInstaller" -ErrorAction SilentlyContinue -Verbose } } Until (!$ProcessesFound)
```
From here, open "Server Manager" on fs01. You'll get the Windows Admin Center pop-up, and instead of x'ing it out like normal, click on the "more information" link. Using this link, you will see an option to install Windows Admin Center. Clicking this will download a .msi file on your device, which you can then run and follow the installer prompts. Defaults are okay. **Make sure that you've networked and domain joined your device first!**.

Now, (if not already installed) install Google Chrome on wks01. 

Assuming you used the defaults, when you browse to your fs01 domain name in the web browser on port 443 from wks01, you should be prompted to log in and access Windows Admin Center. From here, you'll need to add devices.

There's an option to add servers and Windows PCs, you'll need to add ad01 and fs01 as servers, and wks01 as a Windows PC. This can be done via domain name, and you should be able to add them relatively easily but bear in mind you might get a couple of warnings when adding the workstation, as there is still some work that needs to be done later to get that configured properly.

Because Windows Admin Center is "extensible", you'll need to navigate to the "Extensions" tab and add DNS and Active Directory (install them) on Windows Admin Center (WAC). Once this is done, you'll need to make sure that the account(s) that are managing the devices have privileges to manage DNS and AD, that way your content will populate in WAC within the "Tools" tab. 
 
Another worthwhile tool within WAC is that you can remotely access PowerShell in a session. 
 
The last step we explored in the lab was using a remote desktop to view wks01 from WAC (this was browsed to on fs01 for testing purposes). The first issue you'll need to account for is that the existing permissions and firewall rules won't let you do this by default, you'll need to create a Group Policy Object (GPO) to "fix" the issue. Once that is set up (as shown in the tutorial below), you'll need to log out of the workstation locally so that you can access the workstation through a remote desktop.

[GPO to "fix" Windows Admin Center](https://server-essentials.com/support/windows-admin-center-connection-error-winrm-cannot-complete-the-operation)

# Issues and Troubleshooting
During this lab, I had to double-check older documentation I had on domain joining since there were a couple of small hiccups that slowed me down at first with domain joining the workstation and fs01. Once I got past those small issues (it primarily involved pointing the DNS server to the ad01 IP), I spent more time researching how to set up a GPO to fix the WAC access to the workstation issue. Once I found the documentation shown above, I was able to edit the firewall rule and get WinRM configured properly so that things worked as expected.
# Reflection
This lab as a whole wasn't too difficult and was a great extension of previously learned sysadmin concepts. Revisiting GPOs was a little finicky, but my understanding of how the GPOs worked was relatively straightforward and I didn't have any unusual troubleshooting issues during the lab (that weren't expected at least).