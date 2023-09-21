# Securing SSH

### Disabling roots access to ssh
Using a dhcp server as reference.

Edit the file `/etc/ssh/sshd_config`

Find the line `PermitRootLogin yes`, it may have a comment (`#`) at the beginning, this needs to be removed to work.

Before: 

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/8efb73c4-2ad1-45e7-8ac5-c3aa06d1c381)

After: 

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/83f46b89-a965-4698-a232-ad718089f4ee)

After saving the file, restart sshd with the command `sudo systemctl restart sshd`

### Checking to make sure it works
To check we will attempt to ssh in from another machine.

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/9ab5da7f-b21b-48f4-bdcb-344462903a1f)

And the log shows why it was denied.

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/cccdc35e-40b7-4d7a-ab5c-420f6212b15e)

The uid of _root_ is `0`. The uid of _users_ start at `1000`. There is a requirement put in place that the uid must be greater than or equal to `1000`.

### END