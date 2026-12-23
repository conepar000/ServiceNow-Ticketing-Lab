<h1>ServiceNow Ticketing HomeLab</h1>

 ### [YouTube Demonstration](https://youtu.be/7eJexJVCqJo)

<h2>Description</h2>
This project takes an in-depth look at the ServiceNow program and specifically the ticket system functionality. We will learn how to create tickets, assign tickets, set priorities, rules for automation, categories, understand SLAs, etc. If you want to progress in your IT journey, a ticketing homelab like this one is a perfect place to start to build fundamentals which you will need for professional settings. Thank you for visiting and lets get into it!
<br />

<h2>Environments Used </h2>

- <b>Windows 11 VM</b>
- <b>ServiceNow Developer Mode (Free)</b>


<h2>Home Lab walk-through:</h2>
 
<p align="center">
To start off, visit https://signon.servicenow.com/x_snc_sso_auth.do?pageId=login and create a free account. Click 'Start Building', 'Request Instance', then select any instance:   <br/>
<img src="https://i.imgur.com/8oQGUn6.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Creating assignment groups is a great way to make granular organization within an company. Here, we will have an example company: HTS: HoustonTech Solutions. It will have 4 major groups: Service Desk, dealing with Tier 1 initial triage of ticket. Desktop Support, tier 2 helping with software, hardware, and endpoint management. Infrastructure will deal with Active Directory, network and user admin incidents. Lastly, the Security group will handle security incidents and suspicious activity.  <br/>
<img src="https://i.imgur.com/y0G1MeJ.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Here, we will create an example user, 'Michael Williams'. He will belong to the IT department and his group will be service desk, so that any tickets assigned to that group, he will get. Next, we will go to the bottom tab, Roles, Edit, and add 'itil'. This contains incident tracking capabilities that will give him full access to the functionality of the IT Service Desk job.   <br/>
<img src="https://i.imgur.com/pCNpbzF.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Our example user, Carla Humble, submits a ticket about a problem she is having with accessing the shared network folder. In this page, we can give category, assign priority: via impact and urgency, and appoint an assignment group, so the ticket goes to the right department to resolve the issue. A description is given for context, and below that, comments can be added that will be emailed directly to the user for updates on the situation. There is also a work notes option for coworkers to see about the ticket.  <br/>
<img src="https://i.imgur.com/qwJdNem.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
SLAs(Service Level Agreements) are formal agreements that outline the expected level of service from a provider, defining metrics such as response time, as shown here. This is critical for ensuring quality service. In accordance with the assigned priority level, it gives a time frame to resolve the ticket.  <br/>
<img src="https://i.imgur.com/FrOpXjT.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
After helping the user with the problem, we will want to resolve the ticket. This will be done by filling out the Resolution Information, containing the code and the notes involved with the fix. This will need to be filled out in order to finally resolve the ticket via the top right 'Resolve' button on this page. This resolution information can also be added to the Knowledge Management Base, which we will now take a look at.  <br/>
<img src="https://i.imgur.com/PcV8a9e.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
The Knowledge Base is a place for publishing troubleshooting articles that technicians and employees can reference when needed. To get there, we will search in filters for 'Knowledge'. Here, we will click Actions, then click Create Article. Here we can choose between Standard and Known Error Article. Standard is for information only. Know error is for documenting specific incidents. After, a supervisor will go to Knowledge Center and look that what you create and decide approval and decide to publish or not.    <br/>
<img src="https://i.imgur.com/tfg34xX.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
 <br />
<br />
Change Tickets are done by local IT/Admins that affects the current infrastructure. For example, this could be changing a network device for a new one. This ticket requires approval for the change to occur. It is for documenting/tracking changes to devices on the company network. To find this, go to the All tab, and search exactly 'change_request.list'. This will pull up the Change Requests for new devices. Clicking on New on the top right, it shows us different possible templates we can use for our own situation. For our example, we will just go with Normal. After filling out necessary information, such as Justification, Implementation Plan, Risk and Impact Analysis, Backout Plan, and Test Plan, we can go to 'Closure Information' to say if it was successful. Here we have an example scenario, that would be a possible scenario in a real work environment: <br/>
<img src="https://i.imgur.com/nsxTghA.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
 In order to run a report on tickets that have been resolved, we go to Self Service, Dashboards, Create dashboard. Here as example, we named it 'Ticket Count'. We can add elements like lists and vertical bar charts and classify the data by priority level, along with so much more. Reports allow us to create a visual of the work that has been done.   <br/>
<img src="https://i.imgur.com/JUuEZMi.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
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
