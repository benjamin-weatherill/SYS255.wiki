# Lab 07 - Server Core - Remote Administrator Tools

### Initial Setup

Set the hostname, domain, and IP(Gateway and DNS)

This can all be done using the command `sconfig`

Select option _2_ to set the hostname, restart after applying.

Select option _8_ to set the network configuration.

1. Select 1 to use the network adapter

2. Select 1 again to set the ip
   
   1. Enter `s` for static IP
   
   2. Enter the IP `10.0.5.8`
   
   3. Enter the subnet mask of `255.255.255.0`
   
   4. Enter default gateway `10.0.5.2`

3. Select 2 to set the DNS
   
   1. Enter the ip of your dns server `10.0.5.6`

4. Select 4 to go back to the main menu

5. Select 1 to enter a domain
   
   1. Enter `D` for domain 
   
   2. Enter your domain
   
   3. If you haven't changed the name, do it now with the prompt
   
   4. Else, restart

6. ![](https://i.imgur.com/hvZYcwu.png)

### Setup AD -> FS

Add a feature to AD

![](https://i.imgur.com/FTAnfT0.png)

Right click on All Servers, and select Add Server

Find your server and clock OK

![](https://i.imgur.com/VCCF1bj.png)

### Updating structure on AD

In AD Users and Computers:

tbd

### Getting the file server up

Using Net Shell (netsh) to open the firewall for managing the File Server

![](https://i.imgur.com/dXn8gMV.png)

Access the FSRM

![](https://i.imgur.com/5mEwnUm.png)

Create a new Share using Server Manger

In Server Manager -> File and Storage Serviced -> Shares

Right click and select `New Share...`

![](https://i.imgur.com/Un7B07T.png)

Choose the SMB Share - Quick option, then select the fs01 server

![](https://i.imgur.com/hjCc1sW.png)

Enter your name for the share

![](https://i.imgur.com/CphOU0g.png)

### Assigning a Drive Letter with Group Policy

Open the Group Policy Manger

Right click on a Users OU and select `Create a GPO in this domain, and Link it here...`

Enter a name for it e.g. `Users - Mapped Drives`

Left click on it and make sure it is in the Users

![](https://i.imgur.com/Lgt83Gs.png)

Right click on the GPO and navigate to Drive Maps

`User Configuration`->`Preferences`->`Windows Settings`->`Drive Maps` 

![](https://i.imgur.com/E6i4BGY.png)

Right click on `Drive Maps` and select `New`->`Mapped Drive`

![](https://i.imgur.com/hCvJGXn.png)

Fill out the information for the Share and select a drive letter

Change the _Action:_ to `Create`

Check the `Reconnect` option

Head over the the _Common_ tab

![](https://i.imgur.com/KdW9U9g.png)

Make sure the two options shown are selected

Click on `Targeting...`

Select `New Item` and from the list `Security Group`

![](https://i.imgur.com/ZKPKVdL.png)

Click on the three dots on the right

![](https://i.imgur.com/7Kbw1r6.png)

Enter the group name and click `Check Names`

![](https://i.imgur.com/yCEaThQ.png)

Then select `OK`.



Now you should have a new Drive Map:
![](https://i.imgur.com/x7g5PBh.png)

---

Screenshot showing that it worked!

![](https://i.imgur.com/QxDteGL.png)
