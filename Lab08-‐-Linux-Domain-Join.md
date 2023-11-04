# Linux Domain Join

System: Centos 7

IP: 10.0.5.4



### Installation

There are a few programs necessary to domain join a linux machine.



`sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`



Once it is all installed, make sure your time is consistent across the system you are attempting to join and the AD server.



Command to join network:

`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`

If prompted to enter your domain admin password, you did everything correctly. Enter your password and you should be joined to the domain.

To check if you are domain joined use `realm list`.



Now you can log in via ssh or locally with a domain user account.



Your computer should also appear in your AD Users and Computers configuration.



### END
