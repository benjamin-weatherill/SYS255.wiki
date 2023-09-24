# Linux File Permissions

### Creating Users in Linux
To add a user, run the command `sudo useradd -p [password] [username]`

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/90d071a5-9c27-4267-b7ee-c98171e01ef6)

### Creating Groups in Linux
To create a group, run the command `sudo groupadd [groupname]`

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/0bd9340d-1ad7-4a1c-a0c9-d574bd076a12)

### Adding Users to Groups
To add a user to a group use the command `sudo usermod -aG [groupname] [username]`

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/79d0ecc1-79d6-48f4-ab88-8f983da217f3)

### Changing a Directories/Files Group
To change the group of a directory or file use the command `sudo chgrp [groupname] [file/dir name/path]`

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/e44657db-1295-4544-b68e-134e0e806f40)

### Changing Directory/File Permissions
To change the permissions of a file or directory use the command `sudo chmod [permission] [file/dir name/path]`

Here is a directory being changed to not allow _others_ to read, write, or execute.

![image](https://github.com/benjamin-weatherill/SYS255/assets/36055231/d6e99db1-b9be-423e-a7a0-bfa764210f41)

Here is a chart of the permissions. Combining the numeric values will give you your _[permisson]_.

![resultado-de-imagen-de-chmod-permissions-3531601755](https://github.com/benjamin-weatherill/SYS255/assets/36055231/a745c6f0-2f37-4696-8d3f-993dde03eb6c)

You can also use the letters where `u` represents the user, `g` represents the group, and `o` represents the others. 

This can be combined with a `+` or `-` to denote whether you are giving or taking permissions. 

And at the end combining with `r` for read, `w` for write, and `x` for execute. 

You can use a `,` (comma) to separate the user,group,other permissions.

All together an example where you are giving the user permission to read and write to a file called _example.txt_:

`chmod u+rw example.txt`




---



### Misc

#### Creating a directory
This will create a directory.

`mkdir [directoryname]` 

#### Creating a file with text in it
This will create a file in your local directory with the text in it.

`echo [text] > [filename.txt]` 

#### Moving files
This will move a file from place a to place b

`mv [filename] [pathToDestination]` 

You can also specify a path to the file you want to move instead of using a file in a your local directory.

#### Quickly viewing the contents of a short file
This will print out everything in the file at once.

`cat [filename]` 

#### Viewing a longer file
This will print out the file in sections, allowing you to move around in the file contents.

`less [filename]` 

###### Controls
`space` will move down in the file

`b` will move up in the file

`/[string]` will search for _string_ in the file

`/` will file the next instance of the searched _string_


### END

