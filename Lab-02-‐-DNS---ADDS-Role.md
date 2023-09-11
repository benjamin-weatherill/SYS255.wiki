# Windows Server 2019 Configuration

### Set up network information
Follow instructions for setting up the network from [Windows Setup](https://github.com/benjamin-weatherill/SYS255/wiki/Lab01-%E2%80%90-Virtual-Firewall-and-Windows-10-Configuration#custom-network-settings).

### Server Manager
Launch the Server Manager from the start menu.

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/b7336fb5-a1ce-4487-885a-f93100b1de6a)

### Installing the ADDS Role
1. Open Server Manager. From the Manage menu, Select Add Roles and Features
2. Select Active Directory Domain Services->Add Features. Pick Active Directory Domain
3. Follow the installation GUI changing things as necessary.
4. Choose the restart destination server option, and select yes on the confirmation dialog.

### Promotion
After installation, we need to configure our server to be the primary domain controller for our
domain (yourname.local). Select the link to Promote this server to a domain controller. Make
absolutely sure you have set the hostname before moving forward with promoting this system.

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/c408e15b-5401-4aaf-9453-0d00548ffe5b)

1. Create a new forest
2. Name the forest _name_.local
3. Enter a DSRM password. 
   1. This password is used to recover the directory in case of error. 
   2. You would use it in production if things went terribly wrong.

### DNS Error
Because we gave our environment a .local top level domain(TLD), an error is indicated during
installation. Valid top level domains are domains like .com, .gov, .edu, .net. Because this is an
internal domain, we will leave it as is. The naming of local domains is the subject of many
debates among systems administrators.

### After Install | DNS
After the installation is complete and the machine is rebooted, log in using the Domain Admin instead of a local admin.

Your DNS will now point to 127.0.0.1 (local loopback). 

### Adding DNS Records and the DNS Manager
1. Access the DNS Manager by clicking on `DNS` in the left-hand menu, then right clicking on your named computer and selecting DNS Manager. 
2. Expand the Forward Lookup Zones folder, and then the one with your computer name. 
3. Right click on your named folder and click on New Host (A or AAA).
4. Enter a Host (the hostname of the computer you want to add will do).
5. Make sure the Fully qualified domain name (FQDN) is correct.
6. Enter an IP Address.
7. Make sure the Create _or_ Update associated pointer (PTR) record box is checked.
8. Click OK.

### Reverse DNS
Add a reverse primary lookup for all IP Addresses in your network by selecting the New Zone options from the right click(context) menu. Use the defaults.

### Create Named Domain Users
We will create a domain admin user and a domain user with no privileges.

1. On the Left-hand menu, select `AD DS` and right clicking on the named computer.
2. Select the Active Directory Users and Computers option.
3. Under the Domain's User folder, add a new User.
4. Fill out the information for the name, and give the username something to distinguish it as an admin account.
5. Set a password for the user
6. Uncheck _User must change password at next logon_
7. Check _Password never expires_

#### Adding the user to a group
1. Right click on the newly created user.
2. Select _Add to group_.
3. To make this user an **Admin** add it to the group `Domain Admins`.
   1. You can also add it to any other groups you have in the domain

### Adding a computer to the domain
1. Set the DNS of the computer to the IP Address of the domain server
2. Follow the instructions to change the hostname [here](https://github.com/benjamin-weatherill/SYS255/wiki/Lab01-%E2%80%90-Virtual-Firewall-and-Windows-10-Configuration#change-hostname) but instead of changing the hostname change _Member of_ from Workgroup to Domain and put in the name of your domain.
3. You will be prompted for a domain admins credentials, enter them and press OK.
4. You should be welcomed to the domain.
5. Restart the computer.

You should now be able to log into the computer with domain credentials.

### END