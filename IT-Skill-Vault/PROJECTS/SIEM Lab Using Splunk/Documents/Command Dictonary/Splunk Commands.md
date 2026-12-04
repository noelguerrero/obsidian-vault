****
### General Commands

|Query|Purpose|
|---|---|
|`index=main`|Search all events in main|
|`index=main "whoami.exe"`|Search events containing whoami.exe|
|`index=main EventCode=1`|Search process creation events|
|`index=main EventCode=3`|Search network connection events|
|`index=main EventCode=22`|Search DNS query events|
|`index=main source="*Sysmon*"`|Search Sysmon sources|
|`index=main host="DESKTOP-V8T8E5R"`|Search Windows client events|

****
### Splunk SPL Queries Used
The following are only the queries we actually used during our Splunk Forwarder and Sysmon setup and troubleshooting.

|No.|SPL Query|Explanation|
|---|---|---|
|1|`index=main`|Displays all events collected in the main index.|
|2|`index=main earliest=-24h`|Searches events collected within the last 24 hours.|
|3|`index=main earliest=-24h \\| stats count by host, source, sourcetype`|Counts events grouped by hostname, source, and sourcetype to verify incoming data.|
|4|`index=main host="DESKTOP-V8T8E5R"`|Searches events originating from the Windows 10 client VM.|
|5|`index=main host="DESKTOP-V8T8E5R" \\| stats count by source, sourcetype`|Checks which Windows event logs are being forwarded.|
|6|`index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational"`|Searches events from the Sysmon Operational channel.|
|7|`index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational" "whoami"`|Searches Sysmon events containing the keyword `whoami`.|
|8|`index=main "whoami.exe"`|Searches all indexed events containing `whoami.exe`.|

****
