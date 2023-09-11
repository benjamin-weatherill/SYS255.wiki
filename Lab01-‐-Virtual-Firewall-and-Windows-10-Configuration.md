# Windows Configuration

### Change Hostname
Press `Windows+R` to get the Run box and type in `systempropertiescomputername` and hit Enter or press OK. Now click on Change. After changing the name click OK and then OK again. It will prompt you to restart, once the computer is restarted the hostname will be updated.

### Custom Network Settings
Press `Windows+R` to get the Run box and type in `ncpa.cpl`. This will give you the network adapter settings. From here you can select an adapter you would like to configure to use and right click, and click on Properties. Click on `Internet Protocol Version 4 (TCP/IPV4)` and Properties. From here click on `Use the following IP address` and fill in the information. Then fill in the DNS server information and click OK.

# Pfsense Configuration

### Set Interface IP Address
- Select 2 to Set interface IP Address
  - Select 1 again to pick the WAN interface
  - Do not use DHCP for the WAN IPv4 address
  - You are using a 24 bit subnet mask
  - For the WAN, your upstream gateway is 10.0.17.2
  - Use the gateway as your IPv4 name server as well
  - We will not be using IPv6, respond no when asked about DHCP.
  - Press <ENTER> to bypass IPv6 configuration
  - When asked about HTTP for the GUI, respond no (we want to use secure https)
- Select 2 again to configure the other Interface's IP Address
  - Select 2 to pick the LAN interface
  - We are not using DHCP
  - Your LAN IP Address is 10.0.5.2. This is the same for every student.
  - You are using a 24 bit subnet mask
  - You do not have an upstream LAN gateway (you are the gateway for the LAN). Press <ENTER>
  - No DHCP
  - Press <ENTER> to bypass IPv6 configuration
  - Do not enable a LAN DHCP Server
  - Do not revert to HTTP

### GUI Configuration
1. Log into the GUI. 
2. Set general information
   1. Hostname
   2. Domain
   3. Primary DNS
3. Configure WAN Interface
   1. RFC1918 Networks
      1. Uncheck "Block private networks from entering via WAN"
4. System / User Manager
   1. Set Root Password


## END
