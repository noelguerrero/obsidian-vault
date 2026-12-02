****

Display network credentials

```
ip addr
```

****

Check whether a process is listening on TCP or UDP port: `9997`

```
sudo ss -tulnp | grep 9997
```

| Syntax | Meaning                                                                   |
| ------ | ------------------------------------------------------------------------- |
| `sudo` | Executes the command with administrator privileges.                       |
| `ss`   | Displays socket information and network connections.                      |
| `-t`   | Displays TCP sockets.                                                     |
| `-u`   | Displays UDP sockets.                                                     |
| `-l`   | Displays listening sockets.                                               |
| `-n`   | Displays numerical addresses and port numbers instead of resolving names. |
| `-p`   | Displays the process associated with the socket, when permitted.          |
| `\|`   | Pipe operator. Sends the output of one command to another.                |
| `grep` | Searches text for a specified pattern.                                    |
| `9997` | The port number we're searching for.                                      |

****

Check the firewall status

```
sudo ufw status
```

****
