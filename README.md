<h1>ServiceNow Ticketing HomeLab</h1>

 ### [YouTube Demonstration](https://youtu.be/7eJexJVCqJo)

<h2>Description</h2>
This project takes a in-depth look at ServiceNow program and specifically the ticket system functionality. We will learn how to create tickets, assign tickets, set priorities, rules for automation, categories, understand SLAs, etc. If you want to progress in your IT journey, a ticketing homelab like this one is a perfect place to start to build fundamentals which you will need for professional settings. Thank you for visiting and lets get into it!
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
Creating assignment groups is a great way to make granualar organization within an organization. Here, we will have an example company: HTS: HoustonTech Solutions. It will have 4 major groups: Service Desk, dealing with Tier 1 initial triage of ticket. Desktop Support, which is tier 2 helping with software, hardware, and endpoint management. Infrastructue will deal with Active Directory, network and user admin incidents. Lastly, the Security group will handle security incidents and suspicious activity.  <br/>
<img src="https://i.imgur.com/y0G1MeJ.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Here we will create an example user 'Michael Williams'. He will belong to the IT department and his group will be service desk, so that any tickets assigned to that group, he will get. Next, we will go to the bottom tab, Roles, Edit, and add 'itil', which contains Incident Tracking Capabilities that give him full access to the responsibilities of IT Service Desk job.   <br/>
<img src="https://i.imgur.com/pCNpbzF.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Our example User, Carla Humble, submits a ticket about a problem she is having with accessing the shared network folder. In this page, we can give category, assign priority: via impact and urgency, and give assignemnt group, so the ticket goes to the right department to resolve the issue. A description is given for context, and below that Comments can be added that will be emailed to the User for updates on the situation. There is also a Work Notes option for coworkers to see about the ticket.  <br/>
<img src="https://i.imgur.com/qwJdNem.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
SLAs(Service Level Agreements) are formal agreements that outline the expected level of service from a provider, defining metrics such as response time, as shown here. This is critical for ensuring quality service. In tandem with the priority level, it gives a time frame to resolve the ticket.  <br/>
<img src="https://i.imgur.com/FrOpXjT.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
After helping the user with the problem, we will want to resolve the ticket. This will be done by filling out the Resolution Information, containing the code and the notes involved with the fix. This will need to be filled out in order to finally resolve the ticket via the top right 'resolve' button on this page. This resolution information can also be added to the knowledge management base, which we will now take a look at.  <br/>
<img src="https://i.imgur.com/PcV8a9e.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
TALK ABOUT: Service Catalog and Request Fulfillment  <br/>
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
 Thank you for checking out my ServiceNow Ticketing Homelab! For a more in depth look, check out my youtube video for this project.  <br/>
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
