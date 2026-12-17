# Active Directory Project on UTM
 
This project documents building a small Active Directory environment in UTM on an Apple Silicon MacBook Pro. It uses a Windows Server 2022 domain controller (the "server VM") and a Windows 11 Pro machine (the "client VM") joined to the NYCO.local domain.
 
## Step 1: Install Windows Server on the VM
 
I created a new virtual machine in UTM and installed Windows Server 2022 Standard Evaluation (Desktop Experience) to act as my domain controller. I gave it about 4 GB of RAM, 2 CPU cores, and 64 GB of disk space.
 
![Figure 1: Windows Server 2022 installed and running in UTM](images/01-server-running.png)
*Figure 1: Windows Server 2022 installed and running in UTM.*
 
## Step 2: Install Active Directory Domain Services
 
Using Server Manager, I added the Active Directory Domain Services role, then promoted the server to a domain controller for a new domain named NYCO.local. This is the service that stores and manages the users, groups, and computers on the network.
 
![Figure 2: AD DS and DNS roles running in Server Manager](images/02-server-manager-roles.png)
*Figure 2: Server Manager showing the AD DS and DNS roles running after promoting the server to a domain controller.*
 
I saw that my local server had two service errors. Delayed-start services hadn't finished starting after boot up. I found that refreshing the Server Manager dashboard was the solution for fixing the two errors.
 
![Figure 3: Server Manager showing the services error](images/03-services-alert.png)
*Figure 3: Server Manager showing the services error.*
 
## Step 3: Open Active Directory Users and Computers
 
I opened Active Directory Users and Computers from the Start menu, which is where I manage users, groups, and organizational units (OUs). I'll use it for the rest of the lab.
 
![Figure 4: Active Directory Users and Computers showing the new domain](images/04-aduc-domain.png)
*Figure 4: Active Directory Users and Computers showing my new domain.*
 
## Step 4: Creating Organizational Units
 
After opening Active Directory Users and Computers, I created a few OUs: USA, Asia, and Europe, plus Users, Servers, and Computers within the USA OU. They are meant to represent different locations of the company, but for this lab all of the content will be made in the USA OU.
 
![Figure 5: New OUs in Active Directory Users and Computers](images/05-ous.png)
*Figure 5: Active Directory Users and Computers showing the new OUs that were created.*
 
## Step 5: Creating Groups
 
Next, I created a group for all the IT users, named "IT - USA", as well as a distribution list named "Distribution list - IT Admins USA" within the Users OU. I set the group scope to Global, as it's the standard scope for users within a domain, and the group type to Security, because security groups can be assigned permissions and user rights, unlike distribution groups, which are only really used for emails. I also made a distribution group to show the difference from a security group.
 
![Figure 6: IT groups within the Users OU](images/06-groups.png)
*Figure 6: IT groups within the Users OU.*
 
## Step 6: Creating Users
 
I created some users for the USA office. The test user was Emily Smart. Her account was configured to change the password upon logon. This was so that Emily would be the only person who knows her password.
 
![Figure 7: Creating the user Emily Smart](images/07-new-user.png)
*Figure 7: User creation: Emily Smart.*
 
## Step 7: Connecting the Client VM to the Server
 
Next, I attempted to join the client VM to the NYCO.local domain, but I ran into a DNS issue. The client VM could find the domain, but was returning the wrong IP address when using the `nslookup NYCO.local` command. The correct IP was 192.168.64.3, but it was returning the public IP address of 218.38.137.28.
 
![Figure 8: Incorrect result from nslookup](images/08-nslookup-wrong.png)
*Figure 8: Incorrect IP returned when using `nslookup NYCO.local`.*
 
After troubleshooting, I was able to find that the client VM was asking an IPv6 DNS server first. So I did a few things. First, I set the client VM's DNS manually to the NYCO.local domain's IP. I then went into Network Connections, unchecked IPv6 in the adapter's properties, flushed the DNS cache with `ipconfig /flushdns`, and ran `nslookup NYCO.local` again. Once I did that, it returned the correct IP address of 192.168.64.3.
 
![Figure 9: Correct result from nslookup](images/09-nslookup-correct.png)
*Figure 9: Correct IP returned when using `nslookup NYCO.local`.*
 
The final part to join the client VM to the server was to open System Properties with the command `sysdm.cpl`, change the domain of the client VM, and enter my domain, NYCO.local. After entering the administrator credentials, I got the "Welcome to the NYCO.local domain" screen and was prompted to restart the system. From there, I was able to log in with Emily Smart's credentials and run the `whoami` command in the command prompt.
 
![Figure 10: Welcome to the NYCO domain](images/10-welcome-to-domain.png)
*Figure 10: "Welcome to the NYCO.local domain" screen.*
 
![Figure 11: Logging in as Emily Smart](images/11-login.png)
*Figure 11: Logging in to Emily Smart's account.*
 
![Figure 12: whoami output](images/12-whoami.png)
*Figure 12: Running the `whoami` command.*
 
## Problems and Fixes
 
| Symptom | Cause | Fix |
|---|---|---|
| Server Manager showed red alerts for two services | Delayed-start services hadn't finished starting after boot | Waited a few minutes and refreshed the dashboard |
| `nslookup NYCO.local` on the client returned a public IP address | Client VM asked an IPv6 DNS server before my domain controller | Set the client's DNS manually to the server's IP, unchecked IPv6 on the adapter, and flushed the DNS cache with `ipconfig /flushdns` |
 
## Wrap Up
 
This project taught me how the pieces of Active Directory fit together. OUs organize objects like users and computers, while groups are used to assign permissions, and I now understand the difference between security and distribution groups. I also learned how a client connects to a server: a client VM can only join a domain if its DNS points at the domain controller, which I found out when `nslookup` returned a public IP address instead of my server's. Troubleshooting that problem taught me to test one change at a time and confirm each result.
 
## Next Steps
 
There's still a lot for me to learn, so my next project will focus on Group Policy, including a password policy and settings applied to an OU.
 
