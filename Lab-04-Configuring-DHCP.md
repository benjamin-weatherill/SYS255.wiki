# Configuring DHCP

### Install DHCP
Command for CentOS: `sudo yum install dhcp`

Command for Debian(Ubuntu): `sudo apt install dhcp`

Add a `-y` at the end to skip any confirmation

### Configuring DHCP
We will be doing the next bit of configuration as root using `sudo -i`. Commands run by root with be denoted by `#`

Edit the dhcpd.conf file: `# vim /etc/dhcp/dhcpd.conf`

##### Configuration File:
![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/095497b2-ac84-441b-8b23-d1d5983a2498)

Replacing `yourname.local` with your domain .local.

Save and Exit the configuration file.

### Starting DHCP
To start DHCP we need to start the service. We will be using systemctl.

Run:

`# systemctl start dhcpd`

`# systemctl enable dhcpd`

`# systemctl status dhcpd`

### Configuring the Firewall
We will be using firewalld and the firewall-cmd utility.

To view the default firewall configuration run:

`# firewall-cmd --list-all`

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/224515ff-2c3f-4f3f-b0c5-1e3d177f74f0)

##### Add the DHCP to the firewall
DO NOT FORGET THE --permanent

`# firewall-cmd --add-service=dhcp --permanent`

`# firewall-cmd --reload` 

`# firewall-cmd --list-all`

Should now look like this:

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/4b9a5389-743e-42a3-8c15-744daaaa4e20)

### Checking the Logs
Checking the logs for DHCP requests.

The logs are located at `/var/log/messages`. 

To view the logs you can use the command:

`sudo cat /var/log/messages | grep YourWorkstationHostnameOrIP`

### Setting a new lease time
To set a lease time we need to once again edit the `dhcpd.conf` file.

We can do this by using the command `sudo vim /etc/dhcp/dhcpd.conf`

Adding the lines:

`default-lease-time 600;`

`max-lease-time 7200;`

Here is what that configuration file now looks like:

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/cefa3f43-76ae-445e-8f54-72035f0e864e)

After exiting the vim, we need to restart the dhcpd service:

`sudo systemctl restart dhcpd`

### END





