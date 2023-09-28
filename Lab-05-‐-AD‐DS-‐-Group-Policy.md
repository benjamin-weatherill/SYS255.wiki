# AD-DS - Group Policy

### Adding an Organizational Unit (OU)

1. In Server Manager, click the AD DS section in the left hand menu
  
2. Right click on your server
  
   1. Click on `Active Directory Users and Computers`
    
3. Right click on your domain
  
   1. Under `New`, select `Organizational Unit`
    
   2. Enter a name and select `OK`
    

###### Adding OUs inside your OU

1. Right click on an existing OU
  
   1. Under `New`, select `Organizational Unit`
    
   2. Enter a name and select `OK`
    

### Adding Users

Follow [this](https://github.com/benjamin-weatherill/SYS255/wiki/Lab-02-%E2%80%90-DNS---ADDS-Role#create-named-domain-users) to add users but just add them to the Accounts under your new OU instead of the Users in the domain.

### Moving Computers

To move a computer, locate where it currently is. Drag it to the new folder. Select Yes when it gives you a warning.

### Adding Groups

This will be a Global Security Group.

1. Right click on the Groups folder
  
2. Under `New`, select `Group`
  
    1. Enter a group name
    
       1. in this case it will be `custom-desktop`
      
    2. Enter the same name in the _pre-Windows 2000_ Section
    
    3. Select `Global` for the _Group scope_
    
    4. Select `Security` for the _Group type_
    
3. Select `OK` when done
  

[Here](https://github.com/benjamin-weatherill/SYS255/wiki/Lab-02-%E2%80%90-DNS---ADDS-Role#adding-the-user-to-a-group) is information on adding a user to a group

---

###### Accessing Group Policy Manager

1. In main Server Manager window, click in the top right on `Tools`
  
2. Select `Group Policy Management`
  

### Adding Group Policy

1. Right click on your OU
  
2. Click on `Create a GPO in this domain, and Link it here...`
  
3. Enter a name for it
  
   1. I will be naming it `sys255-desktop`
    
4. Leave Source Starter GPO as `(none)`
  
5. Select `OK` to finish
  

Make sure to click on the new GPO after creating it in order to edit it.

### Changing the Security Groups

In the GPO, under `Security Filtering` you can _Add..._, _Remove_, or check _Properties_

###### Adding a group

1. Select _Add..._
  
2. Enter the group name
  
3. Click _Check Names_
  
4. Click _OK_
  

###### Removing a group

1. Select a group to remove
  
2. Click _Remove_
  
3. Click _OK_ on the confirmation message
  
4. In the warming message Click _OK_
  
   1. This does not always show, depending on what you are removing
    

Here is the warning message:

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/911c8fd8-27af-4031-a4e6-0b9debcf3652)

### Preventing a policy from applying to a group

1. Under the Delegation tab, Select Advanced
  
2. Select the group you want to deny
  
3. Under the `Permissions for Domain Computers`
  
    1. Select `Deny` for `Apply group policy`
    
4. Select `OK`
  

You may get a warning message:

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/533f525e-214f-4994-9e27-e311930720e2)

This is okay, just Select `Yes`.

### Editing a user group policy

1. Right click on the GPO and select `Edit...`
  
2. Find the policy you want to edit under the `User Configuration` section
  
3. Right click on it and select `Edit`
  
4. Configure it how you want
  
5. Select `Apply`
  
6. Select `OK`
  

### Editing a computer group policy

###### Disabling Last Login

1. Add a new GPO within the Computers OU
  
   1. I am calling it `DisableLastLogin`
    
2. Click on that GPO
  
   1. Select `OK`
    
3. Add `Domain Computers` to the _Security Filtering_
  
4. Remove `Authenticated Users` from the _Security Filtering_
  
5. Right click on the GPO and select `Edit...`
  
   1. Find the policy in the _Computer Configuration_ section
    
      1. E.g. `Interactive logon: Don't display last signed-in`
      
         1. `Computer Configuration`->`Windows Settings`->`Security Settings`->`Local Policies`->`Security Options`->`Interactive logon: Don't displaylast signed-in`
        
   2. Right click on it, click `Properties`
    
   3. Check the `Define this policy setting` box
    
   4. Select `Enabled`
    
   5. Click `Apply` and then `OK`
    

### END