<h1>ServiceNow Ticketing HomeLab</h1>

 ### [YouTube Demonstration](https://youtu.be/7eJexJVCqJo)

<h2>Description</h2>
This project takes a in-depth look at ServiceNow program and specifically the ticket system functionality. We will learn how to create tickets, assign tickets, set priorities, rules for automation, categories, uderstand SLAs, etc. If you want to progress in your IT journey, a ticketing homelab like this one is a perfect place to start to build fundamentals which you will need for professional settings. Thank you for visiting and lets get into it!
<br />

<h2>Environments Used </h2>

- <b>Windows 11 VM</b>
- <b>ServiceNow Developer Mode (Free)</b>


<h2>Home Lab walk-through:</h2>
 
<p align="center">
To start off, visit https://signon.servicenow.com/x_snc_sso_auth.do?pageId=login and create a free account. Click 'Start Building', 'Request Instance', then select any instance (it does not matter):   <br/>
<img src="https://i.imgur.com/8oQGUn6.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Open Server Manager and go thru 'Add roles and features' and select Active Directory services from there. After that process, click on the flag in the top right of Server Manager to make this a domain controller. Make sure to 'Add a new forest'. Name your Active Directory Domain.  <br/>
<img src="https://i.imgur.com/daRAB2H.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Configure DHCP for our Domain Controller. This server need to have static IP via NAT. DHCP is not recommended for servers since a dynamic IP address can mess up communication to clients. We are gonna want to utilize NAT(Network Address Translation) give to us a private IP that is translated to public IP to communicate with internet. We do this by going to the edit tab on the top, Virtual Network Editor, finding the NAT Subnet address. We will use 127.0.0.1 as the Preferred DNS, since our Domain Controller is our main Active Directory server and we want it to loop back to itself.   <br/>
<img src="https://i.imgur.com/GvyHNMm.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
This will be what our networking set up will look like. We want an external facing NIC for the internet and an internal facing NIC for communicating on internal subnet with Client01. Installing RAS(Remote Access Server) on our Server Manager will allow Client01 to get internet via the pathing that we have set up:  <br/>
<img src="https://i.imgur.com/gH3iV3e.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Adding our Client01 machine to our Active Directory:  <br/>
<img src="https://i.imgur.com/dCvx4C2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Here in Active Directory Users and Computers, we can search MyDomain.int for specific users and unlock their accounts if they get locked out and can also configure password settings here like requiring user to change their password upon logging in:  <br/>
<img src="https://i.imgur.com/RG42pd6.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Right Clicking MyDomain.int on the left hand side, we can search the entire domain for the user with Find Users, Contacts, and Groups. Right clicking on their name upon search, we can choose to Reset Password, this allows administrators to set a temporary password and require the user to change it to their own personal password after logging in:  <br/>
<img src="https://i.imgur.com/sV3Ybi2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
 <br />
<br />
Security Groups allow us to assign user right and permissions when it comes to shared resources access, and file/folder permissions. For good practice, create a Security Group called 'IT Group', within your desired OU, create a Test Folder on desktop, go to folder properties, and there in Security tab, you can add IT Group as a group with permissions to this folder. Here you can decide specfic permission levels like Full control, Modify, Read, etc.  <br/>
<img src="https://i.imgur.com/MYo4gT3.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Sharing Folders on a Network Drive is essential in the workspace. You can use server manager to do this or directly in File Explorer. Go thru This PC, C: drive, adding a folder, going into Properties, Sharing:  <br/>
<img src="https://i.imgur.com/3FoUdL0.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Accessing Group Policy Managment from within Server Manager, we can right click our domain and create new GPOs such as Setting Strong Password Policy, Drive Mapping, Setting a Desktop Wallpaper, Restricting Access to Control Panel, Restricting use of USB storage and so much more. Finding each of these settings to change will depend on its type: Computer Configuration and User Configuration. Computer Config will apply to only local computers, User Config will apply only to users. Policies cannot be changed by users, while Preferences can be:  <br/>
<img src="https://i.imgur.com/kLDrdAf.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
 Thank you for checking out my Active Directory Homelab! For a more in depth look, check out my youtube video for this project.  <br/>
<br />
<br />
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
