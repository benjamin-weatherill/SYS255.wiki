# Setting up DHCP Server
Using a CentOS 7 linux server to give out IP Addresses

### Networking the server
1. Run the command `sudo nmtui`.
2. Select _Edit a connection_.

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/adba6902-3271-4b70-a6e8-370b39558da3)

3. Select _Edit..._.

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/b0f45132-f327-43d6-a9f1-ed908edbc4b6)

4. Edit the configuration to suit your network.

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/3ae251c3-bad9-419f-a892-2f277a627395)

5. Once done, select OK.
6. Select Back.

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/14133cf8-6142-4acf-981a-b0e3f6ac7c5d)

7. If you need to, here you can set a hostname.
8. Select Quit.
9. Run the command `sudo systemctl restart network`

### Adding a Privileged User
1. Run the command `sudo adduser -p <password> <username>` to create a new user.
2. To give the user sudo powers, you need to add them to the _wheel_ group.
3. Run the command `sudo usermod -aG wheel <username>`. This will add them to the sudoers file

### Remote Access
Without any changes to the sshd_config file you should be able to ssh from another machine on the same network by using `ssh <user>@<IP Address or hostname>`.


### END