# NexaCorp Enterprise Infrastructure Lab

This is a homelab project I built to simulate a real enterprise IT environment. The goal was to set up Active Directory from scratch for a fictional 50-person company called NexaCorp with 5 departments, practice real sysadmin tasks like user management and Group Policy, and get hands-on experience with Windows Server on Azure.

I documented everything as I went so I could reference it later and also to practice proper IT documentation habits.

---

## The Company

NexaCorp Ltd is a fictional 50-person company I created for this lab. It has 5 departments:

IT (sysadmin team, that is me)  
Finance  
HR  
Sales  
Engineering  

---

## What I Built

I set up a working Domain Controller in Azure using Windows Server 2022, configured Active Directory with real department structure, created users and security groups, applied Group Policy Objects, and then practiced real support tickets that a sysadmin would deal with daily.

---

## Infrastructure Setup

I used Microsoft Azure to host the server because it let me practice cloud-based infrastructure without needing physical hardware.

Here is what I created in Azure:

Resource Group: NexaCorp-RG  
Region: West US 2  
Virtual Network: NexaCorp-VNet  
VM Name: NexaCorp-DC01  
Operating System: Windows Server 2022 Datacenter Azure Edition  
VM Size: Standard B2ls v2 (2 vCPUs, 4GB RAM)  
Username: nexaadmin  

![Azure VM Creation](screenshots/azure-vm-creation.png)

After the VM was deployed I connected to it using Remote Desktop Protocol (RDP) by entering the public IP address of NexaCorp-DC01 and logging in with the nexaadmin credentials I created.

![RDP Connection](screenshots/rdp-connected.png)

---

## Configuring Active Directory

Once I was inside the server I opened Server Manager and installed the Active Directory Domain Services role through Add Roles and Features.

After installation I promoted the server to a Domain Controller by clicking the flag notification and selecting Promote this server to a domain controller. I chose Add a new forest since NexaCorp had never had Active Directory before and set the domain name as nexacorp.local.

During the Domain Controller Options step I set a DSRM (Directory Services Restore Mode) password. This is an emergency recovery password used if the Domain Controller ever crashes and needs to be recovered.

The server restarted automatically after promotion. When it came back up I logged in as NEXACORP\nexaadmin and confirmed the Server Manager Dashboard showed AD DS and DNS both running.

![Server Manager Dashboard](screenshots/server-manager-dashboard.png)

---

## Network Diagram

```
Internet
    |
Azure Virtual Network
    |
NexaCorp-DC01 (Domain Controller)
    |
Domain: nexacorp.local
    |
------------------------------------------
|          |          |        |          |
IT OU   Finance OU  HR OU  Sales OU  Engineering OU
```

---

## Organizational Units and Users

I opened Active Directory Users and Computers from the Tools menu in Server Manager and created one Organizational Unit for each department under nexacorp.local. Think of OUs like folders that organize employees by department so you can apply different rules to different teams.

![Active Directory Users and Computers](screenshots/OU-security-groups.png)

Here are all the OUs and the users inside each one:

IT  
Nensi Rijal (IT Administrator, that is me)  
Alex Morgan  

Finance  
Sarah Johnson  
Michael Chen  

HR  
Emily Davis  
James Wilson  

Sales  
Maria Garcia  
Robert Taylor  

Engineering  
Priya Pokhrel  
David Kim  

All users were created with the password NexaCorp2024@! and placed inside their respective department OUs.

---

## Security Groups

Security Groups make managing permissions much easier. Instead of giving each person access individually you add them to a group and manage the group. When someone joins or leaves you just add or remove them from the group and their access updates automatically.

I created the following security groups under nexacorp.local:

Finance-Team (members: Sarah Johnson, Michael Chen)  
HR-Team (members: Emily Davis, James Wilson)  
Sales-Team (members: Maria Garcia, Robert Taylor)  
Engineering-Team (members: Priya Pokhrel, David Kim)  
IT-Admins (members: Nensi Rijal, Alex Morgan)  

All groups were created as Global Security groups.

![Security Groups](screenshots/OU-security-groups.png)

---

## Group Policy Objects

Group Policy Objects let you push rules and settings to computers and users automatically through Active Directory. Instead of configuring each computer manually you create a GPO once and it applies to everyone in the linked OU or domain.

I created three GPOs using Group Policy Management from the Tools menu.

### NexaCorp-Password-Policy

This GPO applies to the entire domain (linked to nexacorp.local) and enforces password rules for all employees.

Minimum password length: 10 characters  
Maximum password age: 90 days  
Account lockout threshold: 5 failed attempts  

Path in Group Policy Editor:  
Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy

### Finance-Security-Policy

This GPO applies only to the Finance OU because Finance employees handle sensitive financial data and need stricter controls.

USB drives blocked: All removable storage access denied  
Screen lock timeout: 180 seconds (3 minutes)  

Path for USB:  
Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access > All Removable Storage classes: Deny all access

Path for screen lock:  
User Configuration > Policies > Administrative Templates > Control Panel > Personalization > Screen saver timeout

### NexaCorp-General-Policy

This GPO applies to the entire domain as a baseline security policy for all employees.

Screen lock timeout: 600 seconds (10 minutes)  

![Group Policy Management](screenshots/gpo-management.png)

---

## RBAC Access Policy

RBAC stands for Role Based Access Control. The idea is that employees should only have access to what they need for their job and nothing more. This is called the principle of least privilege.

I documented the access policy for NexaCorp below. In a real company this would be stored in a shared IT documentation system and reviewed quarterly.

Finance-Team has access to the Finance shared folder only  
HR-Team has access to the HR shared folder only  
Sales-Team has access to the Sales folder and the company shared folder  
Engineering-Team has access to the Engineering folder and the company shared folder  
IT-Admins have full administrator access to all systems and folders  

Any changes to access must go through the IT Administrator. Temporary access requests need to be documented with a start date and end date.

---

## Support Tickets Practiced

These are five real-world support scenarios I practiced inside the lab. Each one is something a sysadmin would deal with regularly.

### Ticket 1: Password Reset

User: Sarah Johnson (Finance)  
Issue: User forgot their password and cannot log in  
Resolution: Opened Active Directory Users and Computers, found Sarah Johnson in the Finance OU, right clicked her account and selected Reset Password, set a new temporary password, and checked the box to force her to change it at next login  

### Ticket 2: Employee Offboarding

User: Robert Taylor (Sales)  
Issue: Employee left the company and needs their access removed immediately  
Resolution: Found Robert Taylor in the Sales OU, right clicked and selected Disable Account so he can no longer log in, then moved his account to a new OU called Disabled-Users to keep the directory organized while retaining the account for audit purposes  

### Ticket 3: New Employee Onboarding

User: Emma Thompson (HR)  
Issue: New HR employee starting, needs account created  
Resolution: Right clicked the HR OU and created a new user for Emma Thompson, added her to the HR-Team security group so she automatically gets HR folder access, set a temporary password, and checked User must change password at next logon  

### Ticket 4: Temporary Access Request

User: Sarah Johnson (Finance)  
Issue: Finance manager needs temporary access to Sales folder for a project  
Resolution: Found Sarah Johnson in Active Directory Users and Computers, opened her properties, went to the Member Of tab, and added her to the Sales-Team security group. This gives her temporary Sales folder access without changing her primary Finance role  

### Ticket 5: Security Log Review

Issue: Routine security audit to check for suspicious login activity  
Resolution: Opened Event Viewer from the Windows start menu, navigated to Windows Logs > Security, filtered for Event ID 4625 which shows failed login attempts, reviewed the logs for any unusual patterns or repeated failures from unexpected accounts  

![Event Viewer Security Logs](screenshots/event-viewer-logs.png)

---

## How to Use the Screenshots Folder

I saved screenshots of each major step in a folder called screenshots inside this repository. The screenshots show the Azure portal during VM setup, the Server Manager dashboard after Active Directory was configured, the Active Directory Users and Computers window showing the OUs and users, the Group Policy Management console showing the three GPOs, and the Event Viewer security logs from Ticket 5.

---

## What I Learned

Before this lab I understood Active Directory conceptually but had never actually built it. Going through every step manually made the concepts much more concrete. I now understand why companies use Domain Controllers, why Group Policy exists, and why RBAC documentation matters in a real enterprise environment.

The most interesting part was realizing how interconnected everything is. DNS has to work for Active Directory to work. Active Directory has to work for Group Policy to apply. Group Policy has to work for security rules to enforce. It is all one system and if any part breaks the whole thing can fall apart. That is why sysadmins monitor all of these things together.

I also practiced the kind of documentation habits that real IT teams use daily. Every ticket has a user, an issue, and a resolution. Every policy has a reason behind it. Good documentation is what makes a team efficient especially when someone new joins or something breaks at 2am.

---

## Tools and Technologies Used

Microsoft Azure (VM hosting)  
Windows Server 2022 Datacenter Azure Edition  
Active Directory Domain Services  
Group Policy Management Console  
Active Directory Users and Computers  
Remote Desktop Protocol (RDP)  
Event Viewer  
DNS (automatically configured with AD DS)  

---

## Notes

This lab was built using the Azure free credit account. The VM was stopped after each session to minimize costs. Total estimated cost for the entire project was under 5 dollars. After completing the lab the VM and all resources were deleted from Azure to avoid ongoing charges.

The domain nexacorp.local is a private internal domain used only within this lab environment and does not exist on the public internet.
