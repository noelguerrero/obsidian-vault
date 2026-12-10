**chkrootkit** is used to check for signs of a rootkit on a local system. 

**Rootkit** is a type of malware that can remain hidden on your computer and can be used to cause significant damage to your device by hackers.

**To install chkrootkit**
```terminal
sudo apt install chkrootkit
```

**To used**
```
sudo chkrootkit
```

**To find look for worm in your file system**
```
sudo chkrootkit | grep -i worm
```

- `-i` it ignores the case distinction