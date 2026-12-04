**Objectives:**
Download and configure sysmon

****
### Download the Sysmon
1. Create this directory `C:\Tools\Sysmon`
2. Open the download page.
   **Link:** `https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon`
3. Download the Sysmon ZIP archive and place it into the created directory.
4. Extract the archive.

****
### Prepare the Sysmon Configuration
- created a configuration file named: `sysmonconfig.xml`
- Put this code:
  ```XML
  <Sysmon schemaversion="4.90">
    <HashAlgorithms>SHA256</HashAlgorithms>
    <EventFiltering>
        <ProcessCreate onmatch="exclude" />
        <NetworkConnect onmatch="exclude" />
        <DnsQuery onmatch="exclude" />
        <FileCreate onmatch="exclude" />
        <RegistryEvent onmatch="exclude" />
    </EventFiltering>
</Sysmon>
  ```

**Explanation of the configuration**

|Configuration|Purpose|
|---|---|
|`schemaversion="4.90"`|XML configuration schema version|
|`HashAlgorithms`|Specifies SHA256 hashing|
|`EventFiltering`|Defines which events Sysmon monitors or filters|
|`ProcessCreate`|Process creation events|
|`NetworkConnect`|Network connection events|
|`DnsQuery`|DNS query events|
|`FileCreate`|File creation events|
|`RegistryEvent`|Registry activity events|
|`onmatch="exclude"`|Excludes matching events|

****
### Install Sysmon
1. Open Powershell as Administrator
2. Navigate to the sysmin directory
```powershell
cd C:\Tools\Sysmon
```
3. Install Sysmon using the configuration file:
   ```powershell
   .\Sysmon64.exe -accepteula -i .\sysmonconfig.xml
   ```

Explanation:

|Parameter|Meaning|
|---|---|
|`.\Sysmon64.exe`|Runs the Sysmon executable in the current directory|
|`-accepteula`|Automatically accepts the license agreement|
|`-i`|Installs the Sysmon service and driver|
|`.\sysmonconfig.xml`|Applies the specified configuration|

Note: If Sysmon is already installed and you only need to apply a new configuration, use:
```
.\Sysmon64.exe -c .\sysmonconfig.xml
```

****
### Verify the Sysmon installation

After installation, check the Sysmon service:

```
Get-Service *Sysmon*
```

You should see a running Sysmon service.

Next, verify that Sysmon is generating events:

```
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10
```

For a cleaner output:

```
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10 |
Format-Table TimeCreated, Id, ProviderName -AutoSize
```

The expected event log location is:

```
Applications and Services Logs
    Microsoft
        Windows
            Sysmon
                Operational
```

You can also open it through:
1. Press `Win + R`.
2. Enter `eventvwr.msc`.
3. Navigate to the Sysmon Operational log.

****
### Configure Splunk Universal Forwarder to collect Sysmon
Sysmon stores its events in the Windows Event Log. Splunk Universal Forwarder must be configured to read that channel and forward its events to Ubuntu.

1. Locate `inputs.conf` in this directory
   ```
   C:\Program Files\SplunkUniversalForwarder\etc\system\local\
   ```
If doesn't exist, create one.

2. Open Notedpad as Administrator and navigate into the `inputs.conf` and put this:
```INI
[WinEventLog://System]
disabled = 0
index = main
renderXml = 1

[WinEventLog://Security]
disabled = 0
index = main
renderXml = 1

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = main
renderXml = 1
```

Explanation:

|Setting|Purpose|
|---|---|
|`WinEventLog://`|Tells Splunk to collect Windows Event Logs|
|`System`|Collects Windows system events|
|`Security`|Collects Windows security events|
|`Microsoft-Windows-Sysmon/Operational`|Collects Sysmon events|
|`disabled = 0`|Enables the input|
|`index = main`|Sends events to the main index|
|`renderXml = 1`|Preserves events in XML format|

3. Restart the forwarder
```powershell
Restart-Service SplunkForwarder
```

4. Then check the service
```powershell
Get-Service SplunkForwarder
```

**Output:**
```
Status   Name
------   ----
Running  SplunkForwarder
```

5. Verify the loaded configuration
```
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" btool inputs list --debug
```

This displays the effective input configuration and identifies which configuration file supplies each setting.

Look for
```
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = main
renderXml = 1
```

****
### Troubleshoot Sysmon Forwarding Permission

Changed the service account to Local System.
1. Press `Win + R`.
2. Enter `services.msc`.
3. Find `SplunkForwarder`.
4. Right-click and select Properties.
5. Open the Log On tab.
6. Select **Local System account**.
7. Leave desktop interaction unchecked.
8. Apply the changes.
9. Restart the service.

Verify the service account:

```
Get-CimInstance Win32_Service -Filter "Name='SplunkForwarder'" |
Select-Object Name, State, StartName
```

Expected:

```
Name            State    StartName
----            -----    ---------
SplunkForwarder Running LocalSystem
```

****
### Verify Sysmon events in Ubuntu Splunk
Once the Forwarder is running and collecting events, open Splunk Enterprise on Ubuntu:

```
http://localhost:8000
```

Go to **Search & Reporting**.

Set the time range to Last 24 hours.

 **Test 1: Verify Windows event forwarding**

```
index=main host="DESKTOP-V8T8E5R"
| stats count by source, sourcetype
```

This checks which Windows event sources are arriving.

**Test 2: Verify Sysmon forwarding**

```
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
```

This searches for events collected from Sysmon.

**Test 3: Count Sysmon events by source**

```
index=main source="*Sysmon*"
| stats count by host, source, sourcetype
```

**Test 4: Search for Process Creation**

```
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
```

Event ID 1 records process creation.

**Test 5: Search for Network Connections**

```
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3
```

Event ID 3 records network connections.

**Test 6: Search for DNS Queries**

```
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=22
```

****
### Test the collection using Windows commands
We used simple Windows commands to generate activity for investigation.

Open PowerShell on the Windows 10 client.

Execute:

```
whoami
```

This displays the currently logged-in Windows account.

Next:

```
ipconfig
```

This displays network adapter information.

Next:

```
nslookup google.com
```

This performs a DNS lookup.

These commands provide useful test activity for our SOC lab.


**Search for whoami in Splunk**
Our initial search:

```
index=main "whoami.exe"
```

returned 15 matching events.

However, not all were process executions. One visible result was Event ID 11, showing creation of a Prefetch file associated with `WHOAMI.EXE`.

To identify actual process creation, use:

```
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational" "whoami.exe"
| rex field=_raw "<EventID>(?<SysmonEventID>\d+)</EventID>"
| search SysmonEventID=1
| table _time host SysmonEventID _raw
```

**Important:** A search for a filename alone does not prove that a process was executed. Always inspect the Event ID and event details.