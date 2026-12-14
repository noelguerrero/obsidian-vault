## **1. Main Event XML Elements**

|Element|Example XML Data|Description|
|---|---|---|
|Event|`<Event>...</Event>`|Root element containing the entire event.|
|System|`<System>...</System>`|Contains event metadata.|
|Provider|`<Provider Name="Microsoft-Windows-Sysmon" />`|Identifies the event provider.|
|EventID|`<EventID>1</EventID>`|Identifies the event type.|
|Version|`<Version>5</Version>`|Version of the event definition.|
|Level|`<Level>4</Level>`|Indicates event severity.|
|Task|`<Task>1</Task>`|Identifies the event task category.|
|Opcode|`<Opcode>0</Opcode>`|Identifies the operation type.|
|Keywords|`<Keywords>0x8000000000000000</Keywords>`|Classifies the event using keywords.|
|TimeCreated|`<TimeCreated SystemTime="2026-12-14T10:00:00.000Z" />`|Records when the event was generated.|
|EventRecordID|`<EventRecordID>12345</EventRecordID>`|Unique record number in the event log.|
|Correlation|`<Correlation ActivityID="{GUID}" />`|Links related activities.|
|Execution|`<Execution ProcessID="1000" ThreadID="2000" />`|Identifies the process and thread associated with the event.|
|Channel|`<Channel>Microsoft-Windows-Sysmon/Operational</Channel>`|Identifies the event log channel.|
|Computer|`<Computer>DESKTOP-EXAMPLE</Computer>`|Identifies the computer that generated the event.|
|Security|`<Security UserID="S-1-5-18" />`|Contains the associated security identifier.|

## **2. XML Attributes**

|Attribute|Example XML Data|Description|
|---|---|---|
|Name|`<Provider Name="Microsoft-Windows-Sysmon" />`|Specifies the provider name.|
|Guid|`<Provider Guid="{GUID}" />`|Identifies the provider using a GUID.|
|SystemTime|`<TimeCreated SystemTime="2026-12-14T10:00:00Z" />`|Timestamp in UTC.|
|ActivityID|`<Correlation ActivityID="{GUID}" />`|Identifies a related activity.|
|ProcessID|`<Execution ProcessID="1000" />`|Process identifier.|
|ThreadID|`<Execution ThreadID="2000" />`|Thread identifier.|
|UserID|`<Security UserID="S-1-5-18" />`|Security identifier of a user.|

## **3. Event Data Elements**

|Element|Example XML Data|Description|
|---|---|---|
|EventData|`<EventData>...</EventData>`|Contains event-specific data fields.|
|Data|`<Data Name="Image">C:\Windows\System32\whoami.exe</Data>`|Contains an individual event data value.|
|UserData|`<UserData>...</UserData>`|Contains structured provider-specific event information.|

## **4. Common Event Data Fields**

These are examples of named data fields commonly encountered in Windows Security and Sysmon events.

| Element / Field   | Example XML Data                                              | Description                          |
| ----------------- | ------------------------------------------------------------- | ------------------------------------ |
| RuleName          | `<Data Name="RuleName">-</Data>`                              | Rule name associated with the event. |
| UtcTime           | `<Data Name="UtcTime">2026-12-14 10:00:00.000</Data>`         | Event timestamp in UTC.              |
| SubjectUserName   | `<Data Name="SubjectUserName">Administrator</Data>`           | Username initiating an action.       |
| TargetUserName    | `<Data Name="TargetUserName">testuser</Data>`                 | Account being targeted.              |
| SubjectDomainName | `<Data Name="SubjectDomainName">DESKTOP</Data>`               | Domain of the initiating account.    |
| TargetDomainName  | `<Data Name="TargetDomainName">DESKTOP</Data>`                | Domain of the targeted account.      |
| LogonType         | `<Data Name="LogonType">2</Data>`                             | Type of logon attempt.               |
| IpAddress         | `<Data Name="IpAddress">192.168.1.10</Data>`                  | Source IP address.                   |
| IpPort            | `<Data Name="IpPort">49152</Data>`                            | Source port.                         |
| ProcessGuid       | `<Data Name="ProcessGuid">{GUID}</Data>`                      | Unique Sysmon process identifier.    |
| ProcessId         | `<Data Name="ProcessId">1234</Data>`                          | Process identifier.                  |
| Image             | `<Data Name="Image">C:\Windows\System32\whoami.exe</Data>`    | Executable path.                     |
| CommandLine       | `<Data Name="CommandLine">whoami</Data>`                      | Command used to execute a process.   |
| ParentImage       | `<Data Name="ParentImage">C:\Windows\System32\cmd.exe</Data>` | Parent process executable path.      |
| ParentCommandLine | `<Data Name="ParentCommandLine">cmd.exe</Data>`               | Parent process command line.         |
| TargetFilename    | `<Data Name="TargetFilename">C:\Temp\test.txt</Data>`         | File involved in an event.           |
| DestinationIp     | `<Data Name="DestinationIp">8.8.8.8</Data>`                   | Destination IP address.              |
| DestinationPort   | `<Data Name="DestinationPort">443</Data>`                     | Destination port.                    |
| Protocol          | `<Data Name="Protocol">tcp</Data>`                            | Network protocol.                    |

## **5. Event Level Values**

|Level|Example XML Data|Description|
|---|---|---|
|0|`<Level>0</Level>`|Log Always|
|1|`<Level>1</Level>`|Critical|
|2|`<Level>2</Level>`|Error|
|3|`<Level>3</Level>`|Warning|
|4|`<Level>4</Level>`|Information|
|5|`<Level>5</Level>`|Verbose|

## **XML tag notation guide**

|Notation|Example|Meaning|
|---|---|---|
|Opening and closing tags|`<EventID>1</EventID>`|Has a beginning and ending tag.|
|Self-closing tag|`<Provider Name="Microsoft-Windows-Sysmon" />`|Opens and closes within the same tag.|
|Nested elements|`<System>...</System>`|Contains other XML elements.|
|Attribute|`Name="Microsoft-Windows-Sysmon"`|Provides additional information inside a tag.|
|Placeholder|`...`|Represents omitted content, not literal XML data.|

**Important:** The examples are illustrative. Actual event XML varies depending on the Event ID and provider. Also, `ProcessId` inside Sysmon EventData is different from `ProcessID` inside the System Execution element.

This table can serve as your general XML reference for all five Splunk experiments.