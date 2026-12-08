****
### File Directory Commands

| Command | Description                                           | Syntax                          | Example Command               |
| ------- | ----------------------------------------------------- | ------------------------------- | ----------------------------- |
| `ls`    | Lists the files and folders inside a directory.       | `ls [options] [directory]`      | `ls -l`                       |
| `cd`    | Changes your current directory (folder).              | `cd <directory>`                | `cd Documents`                |
| `mkdir` | Creates a new directory (folder).                     | `mkdir <directory>`             | `mkdir Projects`              |
| `cp`    | Copies a file or folder from one location to another. | `cp <source> <destination>`     | `cp file.txt Documents/`      |
| `mv`    | Moves or renames a file or folder.                    | `mv <source> <destination>`     | `mv report.txt Documents/`    |
| `rm`    | Deletes a file or folder.                             | `rm <file>`                     | `rm notes.txt`                |
| `grep`  | Searches for text in a file or command output.        | `grep <pattern> <file>`         | `grep "error" log.txt`        |
| `cat`   | Displays the contents of a text file.                 | `cat <file>`                    | `cat notes.txt`               |
| `pwd`   | Display your current directory                        | `pwd`                           | `pwd`                         |
| `tail`  | Display the latest line of the text file.             | `tail <path/file>`              | `tail /var/log/errorLogs.txt` |
| `touch` | It creates an empty text file.                        | `touch <path/file>`             | `touch desktop/newText.txt`   |
| `chmod` | It change the permission of a file                    | `chmod <permission> <fileName>` | `chmod 665 file.txt`          |
| `chown` | It changes the ownership of the file                  | `chown <owner> <fileName>`      | `sudo chown root file.txt`    |

**Note:** You need to add `sudo` command if the file is from root user.

**Additional Option Used in File directory**:
- `-l` it display the file size, permission, ownership, date of creation, and more
- `-a` show all files
- `>` - redirect, its use when you place or replace a text in a file
- `>>` - append, its use when you add a text to specific file.
- `-r` - recursive, it is paired with `rm` to delete a specific directory and everything inside of it.
- `-n <number>` - you can add this to specify the number of lines that display on the terminal.
- `-f` - to display the outputs in real-time.

**Syntax that encountered in File directory**
- `ls -l` - to see all the details of the file or folder
- `ls -la` - to display all the files, including the hidden files.
- `echo Hello World > text.txt` - it create a hello world text in the text.txt file.
	- note: if the file is not exist, it automatically creates one.
- `ls -l text.txt` - to show if a file is exist
- `cat text.txt` - to display the contents if the specific file.
- `echo Add another text >> text.txt` - to add a text to specific file.
- `rm -r folder1` - it deletes the `folder1` and everything inside of it.
- `mv text.txt cyops_folder1` - move a file to specific folder.
- `mv textNameBefore.txt textNameAfter.txt` - rename a file.


**Permission values for** `chmod`

|Binary|Octal|Permission|Description|
|:-:|:-:|:-:|---|
|000|0|`---`|No access|
|001|1|`--x`|Execute only|
|010|2|`-w-`|Write only|
|011|3|`-wx`|Write and Execute|
|100|4|`r--`|Read only|
|101|5|`r-x`|Read and Execute|
|110|6|`rw-`|Read and Write|
|111|7|`rwx`|Read, Write and Execute|
****
### Navigating at the Directory
- `cd` - back
- `cd .` goes to the current directory.
- `cd ..` goes back / goes to the parent directory
- `cd [path]` - goes to the specific path, 
	- ex: `cd ~/downloads/folder_1`
- `cp` - use to copy and paste a specific file.
	- syn: `cp [file] [path]`, ex: `cp text.txt folder1/` 
- `rm` - use to delete a file or folder/directory
	- syn: `rm [fileName]` ex: `rm text.txt`

****
### File System

| Command  | Description                                                                 | Syntax                              | Example Syntax                  |
| -------- | --------------------------------------------------------------------------- | ----------------------------------- | ------------------------------- |
| `mount`  | it is used to attach file sytem to a directory so you can access its files. | `sudo mount <device> <mount_point>` | `sudo mount /dev/sdb1 /mnt/usb` |
| `umount` | It is used to unmount a file system to a directory                          | `sudo umount <device>`              | `sudo umount /dev/sdb1`         |
