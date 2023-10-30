# DHCP Server on Windows Server 2019

---

Used [this](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server?tabs=powershell) guide to set it up

Installing on fs01 (the file server) a Windows Server 2019

Two methods: GUI and Powershell

---

## Powershell:

Access powershell console of fs01.

### Install the DHCP Server

Use the command `Install-WindowsFeature DHCP -IncludeManagementTools`

### Authorize the DHCP Server

Run the command exchanging `[DNS]` for your dns and `IP` for your IP address

`Add-DhcpServerInDC -DnsName [DNS] -IPAddress [IP]`

To check use the command `Get-DhcpServerInDC`

### Configure the Scope for IPv4

Run the command exchanging the addresses for your prefered addresses and `[NAME]` for your chosen name

`Add-DhcpServerv4Scope -Name "[NAME]" -StartRange 10.0.5.100 -EndRange 10.0.5.150 -SubnetMask 255.255.255.0`

You may need to run this command if your workstation does not have a default gateway.

`Set-DhcpServerv4OptionValue -dnsserver 10.0.5.6 -dnsdomain ben.local -router 10.0.5.2`

Your DHCP should now work. To check, on your workstation run the commands:

`ipconfig /release`

`ipconfig /renew`

`ipconfig /all`

---

## GUI:

### Install the DHCP Server

1. From the Windows desktop, open the **Start** menu, then select **Server Manager**.

2. On the menu, go to **Manage**, then select **Add Roles and Features**.

3. On the **Before you begin** page, select **Next**.

4. On the **Select installation type** page, select the **Role-based or feature-based installation** option, then select **Next**.

5. On the **Select destination server** page, leave the default options, then select **Next**

6. On the **Select server roles** page, select the **DHCP Server** checkbox, and then select **Next**.
   
   1. You're prompted to add features that are required for DHCP Server. If you're happy with the default settings, select **Add Features**.

7. On the **Select features** page, leave the default selections as-is, then select **Next**.

8. On the **DHCP Server** page, review the role description and things to note. When you're finished, select **Next**.

9. On the **Confirm installation selections** page, review the selected roles and features. When you're finished, select **Install** to begin the installation process.

10. Once the installation is complete, select **Close**. The installation doesn't require a reboot.

### Authorize the DHCP Server

1. From the Windows desktop, open the **Start** menu, select **Windows Administrative Tools** > **DHCP**.
2. Expand your DHCP server name, right-click, then select **Authorize**.
3. Authorization can take a few seconds to resolve. Refresh the server 
   list to confirm that the DHCP Server is now authorized. If authorized, a
   green icon should appear in each scope.

### Configure the IPv4 Scope

1. From the Windows desktop, open the **Start** menu, select **Windows Administrative Tools** > **DHCP**.

2. Expand the name of the DHCP Server, right-select **IPv4**, and then select **New Scope**.

3. On the **New Scope Wizard** welcome page, select **Next**.

4. On the **Scope Name** page, in the Name field, type the name of your new scope and select **Next**.

5. On the **IP Address Range page**, specify the range of IP addresses for your DHCP clients and specify the subnet mask, using your preferred method, select **Next**.

6. On the **Add Exclusions and Delay** page, specify any addresses or range of addresses that you don't want the server to distribute, select **Next**.

7. On the **Lease Duration** page, specify the lifespan for the IP addresses assigned to each DHCP client, select **Next**.

8. On the **Configure DHCP Options** page, select **Yes, I want to configure these options now** and then select **Next**.
   
   ```
   Tip
   
   The Configure DHCP Options page lets you configure 
   common DHCP options including IP addresses of routers (default 
   gateways), DNS servers, and WIN settings for your new scope. At minimum,
   you must configure routers and DNS servers before proceeding.
   ```
9. On the **Router (Default Gateway)** page, enter the IP address of the Gateway that DHCP clients should use, then select **Add**.

10. On the **Domain Name and DNS Servers** page, specify
    the domain name that clients use for DNS name resolution. Specify the 
    DNS servers by typing the hostname or the IP address in the correct 
    field. Select **Next**.

11. On the **WINS Servers** page, enter the names and IP
    addresses of any WINS servers that you use in your deployment. If WINS 
    servers aren't present in your deployment, you can select **Next** to skip this step.

12. Use the **Activate Scope** page to activate the DHCP scope. Select **Yes, I want to activate this scope** to enable your DHCP Server to immediately begin assigning IP addresses 
    to clients. You can also activate your new scope at a later time by 
    selecting **No, I will activate this scope later**.

13. Select **Finish** to exit the **New Scope Wizard**.

## Checking Leases via Powershell

Using the commands listed [here](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/?view=windowsserver2022-ps) and more specifically this command [`Get-DhcpServerv4Lease`](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4lease?view=windowsserver2022-ps) I was able to display the leases given by the DHCP server.

The command ran to get the leases is as follows: 

`Get-DhcpServerv4Lease -ComputerName "fs01-benjamin" -ScopeId 10.0.5.0`



### END
