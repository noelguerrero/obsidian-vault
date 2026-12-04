
**Objectives**
Configure the **Splunk Universal Forwarder** on a Windows 10 client to forward logs to the Splunk Enterprise server running on Ubuntu

****
### Download and Install Splunk Universal Forwarder
1. Open a web browser on the Windows 10 VM.
2. Go to the Splunk Downloads page.
3. Download **Splunk Universal Forwarder for Windows (64-bit)**.
4. Save the installer.

****
### Install Splunk Universal Forwarder
1. Double-click the installer.
2. Accept the license agreement.
3. Leave the installation path as the default:
```
C:\Program Files\SplunkUniversalForwarder
```

4. Select **Local System** as the service account.
5. Continue the installation until it completes.

****
### Verify the Installation
1. Open Command Prompt as Administrator
2. Navigate to the Splunk Executable
```
cd "C:\Program Files\SplunkUniversalForwarder\bin"
```
3. Verify the Installation
```
splunk version
```

**Example output:**
```
Splunk Universal Forwarder 10.6.2.5 (build b07ce3b48d58)
```

****
### Configure the Forward Server

Initially, the forward server was configured using the Ubuntu server's IP address.
```
splunk add forward-server <Splunk_Server_IP>:9997
```
Note: to get the IP address in ubuntu server input this in the terminal, then find the IP address of the virtual machine
```
ip addr
```

Example:
```
splunk add forward-server 192.168.100.242:9997
```

**Output:**
```
Added forwarding to: 192.168.56.1:9997
```


Note: You can use this syntax when you input wrong credentials
```
splunk remove forward-server 192.168.100.242:9997
```

Then add again
```
splunk add forward-server 192.168.100.242:9997
```

****
### Verify the Forward Server

Display all configured forwarding servers.
```
splunk list forward-server
```

**Output:**
```
Active forwards:
    192.168.56.1:9997
```

****
### Verify Network Connectivity
Before forwarding logs, verify that the Windows client can reach the Splunk server.

```
ping 192.168.56.1
```

Expected output:

```
Reply from 192.168.56.1: bytes=32 time<1ms TTL=64
```