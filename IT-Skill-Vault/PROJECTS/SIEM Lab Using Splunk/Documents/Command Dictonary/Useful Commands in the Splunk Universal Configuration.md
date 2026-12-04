**Note:** Some commands require Administrator PowerShell. For the Splunk executable commands, use its full path if the Splunk `bin` directory is not in your PATH.

****

| Command                                              | Description                                        |
| ---------------------------------------------------- | -------------------------------------------------- |
| `cd "C:\Program Files\SplunkUniversalForwarder\bin"` | Navigate to the Splunk executable directory.       |
| `splunk version`                                     | Display the installed Universal Forwarder version. |
| `splunk add forward-server <IP>:9997`                | Add a Splunk Enterprise server.                    |
| `splunk list forward-server`                         | Display configured forward servers.                |
| `splunk remove forward-server <IP>:9997`             | Remove an existing forward server.                 |
| `ping 192.168.56.1`                                  | Test connectivity to the Splunk server.            |
| `sudo ss -tlnp \| grep 9997`                         | Verify that Splunk is listening on TCP port 9997.  |

****
### **Windows PowerShell commands**

|Command|Purpose|
|---|---|
|`cd C:\Tools\Sysmon`|Open Sysmon directory|
|`Get-Service *Sysmon*`|Check Sysmon service|
|`Get-Service SplunkForwarder`|Check Forwarder service|
|`Restart-Service SplunkForwarder`|Restart Forwarder|
|`Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10`|Read recent Sysmon events|
|`whoami`|Display current Windows user|
|`ipconfig`|Display network configuration|
|`nslookup google.com`|Test DNS resolution|
|`services.msc`|Open Windows Services|
|`eventvwr.msc`|Open Event Viewer|

****
### **Splunk Universal Forwarder commands**

|Command|Purpose|
|---|---|
|`splunk.exe status`|Check Splunk status|
|`splunk.exe restart`|Restart Forwarder|
|`splunk.exe list forward-server`|Check configured forwarding destinations|
|`splunk.exe btool inputs list --debug`|Inspect effective input configuration|

****
