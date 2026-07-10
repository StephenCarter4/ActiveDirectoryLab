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

Open VirtualBox and create a new Windows 2022 Server
<img width="606" height="260" alt="image" src="https://github.com/user-attachments/assets/1d027aed-3f5b-4e83-8b2d-84308ada8e23" />

 Allocate enough 2GB of memory and 4 CPU cores for the server to use (based on host device capabilities)
<img width="642" height="236" alt="image" src="https://github.com/user-attachments/assets/5baa9f89-b92a-42e3-90e7-7aa2f36e65b9" />

 We want 2 Network adapters enabled.
 Adapter 1 is NAT, this is enabled so the VM can use the host machines IP to connect to the internet
  <img width="561" height="302" alt="image" src="https://github.com/user-attachments/assets/064e9b0d-4e71-4f36-94bd-843a3843c7c5" />
  
Adapter 2 is Internal Network, this is enabled to communicate between virtual machines
<img width="554" height="270" alt="image" src="https://github.com/user-attachments/assets/afb49e59-730d-4b9d-b8c8-f59e5e7b3d36" />

Start the VM and select Windows Server 2022 Desktop Experience (Desktop Experience is required to have a GUI)

Once the install finishes, create a password for the administrator account

Set up adapter 2 (internal network) to communicate with the DC
<img width="337" height="239" alt="image" src="https://github.com/user-attachments/assets/f1474cf3-5c36-4519-b409-d45b568d0aec" />

Rename the PC to 'Domain-Controller'

Add Active Directory Domain Services from Windows Server Manager
<img width="764" height="498" alt="image" src="https://github.com/user-attachments/assets/dba9f5f9-cfb7-4d37-b88f-cdc8d53ee992" />

Promote this server to a domain controller and add a new forest
<img width="764" height="498" alt="image" src="https://github.com/user-attachments/assets/082b117f-a674-4f9d-b62d-20d54120d5e6" />

Add a password for DSRM and restart

Create an 'Admins' folder from Windows Admin Tools > Admin Directory Users and Computers 

<img width="751" height="533" alt="image" src="https://github.com/user-attachments/assets/9c803815-986b-4cf4-9d59-6124dc61c7bd" />

Create a new user and add yourself

<img width="715" height="393" alt="image" src="https://github.com/user-attachments/assets/4871a626-7b72-4844-b007-77391580daac" />


Select user properties to add yourself to Domain Admin

<img width="498" height="452" alt="image" src="https://github.com/user-attachments/assets/e6609978-cd7a-4e26-b806-d6665a071cab" />


Add Remote Access from Windows Server Manager


<img width="750" height="463" alt="image" src="https://github.com/user-attachments/assets/9efd9cf4-560f-47f3-808f-6dd23fdf2fab" />















<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
