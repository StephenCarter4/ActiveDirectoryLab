<h1>Active Directory Home Lab</h1>

<h2>Description</h2>
In this lab I'm going to walk through how to create an Active Directory home lab environment using Oracle Virtual Box.


<h2>Languages and Utilities Used</h2>

- <b>PowerShell</b> 
- <b>Oracle Virtual Box</b>

<h2>Environments Used </h2>

- <b>Windows 10</b> (21H2)
- <b>Windows Server 2022</b>

<h2>Required Downloads:</h2>

- Windows 10 iso, Windows Server 2022 iso, and Oracle VirtualBox
- https://www.microsoft.com/en-us/software-download/windows10
- https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022
- https://www.virtualbox.org/wiki/Downloads

<h2>Program walk-through:</h2>

<p align="center">
Open VirtualBox and create a new Windows 2022 Server <br />
<img width="606" height="260" alt="image" src="https://github.com/user-attachments/assets/1d027aed-3f5b-4e83-8b2d-84308ada8e23" />
<br />
<br />
 Allocate enough 2GB of memory and 4 CPU cores for the server to use (based on host device capabilities) <br />
<img width="642" height="236" alt="image" src="https://github.com/user-attachments/assets/5baa9f89-b92a-42e3-90e7-7aa2f36e65b9" />
<br />
<br />
 We want 2 Network adapters enabled. <br />
 Adapter 1 is NAT, this is enabled so the VM can use the host machines IP to connect to the internet <br />
  <img width="561" height="302" alt="image" src="https://github.com/user-attachments/assets/064e9b0d-4e71-4f36-94bd-843a3843c7c5" />
<br />
<br />  
Adapter 2 is Internal Network, this is enabled to communicate between virtual machines <br />
<img width="554" height="270" alt="image" src="https://github.com/user-attachments/assets/afb49e59-730d-4b9d-b8c8-f59e5e7b3d36" />
<br />
<br />
Start the VM and install Windows Server 2022 Desktop Experience (Desktop Experience is required to have a GUI) <br />
Once the install finishes, create a password for the administrator account <br />
Set up adapter 2 (internal network) to communicate with the DC <br />
<img width="337" height="239" alt="image" src="https://github.com/user-attachments/assets/f1474cf3-5c36-4519-b409-d45b568d0aec" />
<br />
<br />
Rename the PC to 'Domain-Controller' <br />
Add Active Directory Domain Services from Windows Server Manager <br />
<img width="764" height="498" alt="image" src="https://github.com/user-attachments/assets/dba9f5f9-cfb7-4d37-b88f-cdc8d53ee992" />
<br />
<br />
Promote this server to a domain controller and add a new forest <br />
<img width="764" height="498" alt="image" src="https://github.com/user-attachments/assets/082b117f-a674-4f9d-b62d-20d54120d5e6" />
<br />
<br />
Add a password for DSRM and restart <br />
Create an 'Admins' folder from Windows Admin Tools > Admin Directory Users and Computers <br />
<img width="751" height="533" alt="image" src="https://github.com/user-attachments/assets/9c803815-986b-4cf4-9d59-6124dc61c7bd" />
<br />
<br />
Create a new user and add yourself <br />
<img width="715" height="393" alt="image" src="https://github.com/user-attachments/assets/4871a626-7b72-4844-b007-77391580daac" />
<br />
<br />
Select user properties to add yourself to Domain Admin <br />
<img width="498" height="452" alt="image" src="https://github.com/user-attachments/assets/e6609978-cd7a-4e26-b806-d6665a071cab" />
<br />
<br />
Add Remote Access and Routing from Windows Server Manager <br />
<img width="750" height="463" alt="image" src="https://github.com/user-attachments/assets/9efd9cf4-560f-47f3-808f-6dd23fdf2fab" />
<br />
<br />
Next we will configure and enable routing and remote access on the server <br />
Windows Server Manager > Tools > Routing and Remote Access <br />
<img width="561" height="166" alt="image" src="https://github.com/user-attachments/assets/fc7b2c88-1a6a-4ce5-84bb-49e8624b3389" />
<br />
<br />
Select NAT then External adapter (this allows the internal network to connect to the internet) <br />
<img width="492" height="253" alt="image" src="https://github.com/user-attachments/assets/1c94a913-94bc-4c4b-bf18-3d02326c9333" />
<br />
<br />
Add DHCP from Windows Server Manager <br />
<img width="768" height="494" alt="image" src="https://github.com/user-attachments/assets/976d3146-e592-4d8e-8138-3026175cc044" />
<br />
<br />
Next we will configure the DHCP <br />
Windows Server Manager > Tools > DHCP <br />
Add a new scope to IPv4 <br />
<img width="589" height="470" alt="image" src="https://github.com/user-attachments/assets/37cbd7a0-852f-4e97-8325-a800ecfdda8e" />
<br />
<br />
Set the range for useable IP addresses for your network <br />
<img width="512" height="421" alt="image" src="https://github.com/user-attachments/assets/2daafd9c-6438-4254-810a-3f113f6750f0" />
<br />
<br />
Add the IP address of the domain controller, the internal network will use this IP <br />
<img width="498" height="253" alt="image" src="https://github.com/user-attachments/assets/9a5798de-aaff-4a8c-9d58-9f76cd77cbf7" />
<br />
<br />
Once finished, right click the Domain Controller and select 'Authorize' <br /><br />
Optional step to create fake users: <br />
We will run a script that randomly generates users under a new OU called "_EMPLOYEES" <br /> <br />
Download this script on the server <br />
https://github.com/joshmadakor1/AD_PS/blob/master/Generate-Names-Create-Users.ps1 <br /> <br />
Run Windows Powershell ISE as Administrator then select File > Open > Script <br />
Run the script and you'll see users being created <br />
<img width="897" height="624" alt="image" src="https://github.com/user-attachments/assets/48b28cd7-c3a6-48b6-b69c-d11ba39168a1" />
<br />
<br />
Next we will set up a 'Client' VM that will act as a computer on our internal network <br />
In VirtualBox Manager create a new Windows 10 environment <br /> 
<img width="609" height="288" alt="image" src="https://github.com/user-attachments/assets/b4979954-61d4-4cf8-b3d2-55ef72248134" />
<br />
<br />
Change the memory to 2GB and the CPUs to 2 <br />
<img width="617" height="165" alt="image" src="https://github.com/user-attachments/assets/1004ca45-2e0c-47f3-9cf9-f58a83f6df7b" />
<br />
<br />
Open the Settings > Network > Change Adapter 1 to Internal Network <br />
<img width="561" height="288" alt="image" src="https://github.com/user-attachments/assets/7425eaa2-d08a-436f-9fb0-5dcb5e1deb6b" />
<br />
<br />
Open the Client VM and install Windows 10 Pro <br />
Add a username for the account <br />
Once logged in, go to This PC > Rename this PC (advanced) > Change <br />
<img width="368" height="455" alt="image" src="https://github.com/user-attachments/assets/892f0806-7108-4e7d-bf7e-701f9bfbe44b" />
<br />
<br />
Log in with admin credentials <br />
Now you have a working home lab with Active Directory, DHCP, Admins, and user accounts <br />
























<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
