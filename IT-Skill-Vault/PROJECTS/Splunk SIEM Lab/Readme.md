# Splunk SIEM Lab — Home SOC Analyst Laboratory

A hands-on Security Information and Event Management (SIEM) laboratory built to practice the work of a beginner Security Operations Center (SOC) analyst. The project uses Splunk Enterprise to collect and investigate Windows endpoint telemetry, with Sysmon and Windows event logs as the primary sources.

The repository contains the lab setup instructions, configuration notes, troubleshooting references, SPL searches, and practical security experiments. It is intended to help another learner understand the environment and reproduce the exercises.

---

## 1. Project Overview

### Objective

Build a small home SOC environment where security events can be generated on a Windows endpoint, forwarded to a central Splunk instance, searched, and investigated.

The lab focuses on the basic investigation workflow:

1. Generate an activity on the Windows endpoint.
2. Confirm that Windows or Sysmon recorded the activity.
3. Forward the relevant event logs to Splunk.
4. Search for the events using Search Processing Language (SPL).
5. Inspect event fields and interpret what happened.
6. Record the findings from a SOC analyst's perspective.

### What this project demonstrates

- Deploying and configuring Splunk Enterprise.
- Configuring a Windows endpoint to forward event logs.
- Using Sysmon to collect detailed endpoint telemetry.
- Searching Windows events with SPL.
- Identifying process execution, failed logons, PowerShell activity, and network connections.
- Reading Windows Event Viewer XML and recognizing common event elements.
- Investigating event details and documenting findings.

This is a learning laboratory, not a production SIEM deployment or a complete enterprise SOC.

---

## 2. Lab Architecture

### Components and responsibilities

|Component|Role|Responsibility|
|---|---|---|
|Ubuntu Linux 24.04 VM|SIEM server|Hosts Splunk Enterprise and receives forwarded logs from the Windows client.|
|Windows 10 VM|Client / monitored endpoint|Generates Windows security, process, PowerShell, and network activity.|
|Kali Linux VM|Attacker / test machine|Provides a separate machine for controlled security simulations.|
|Splunk Enterprise|SIEM platform|Receives, indexes, searches, and analyzes collected events.|
|Splunk Universal Forwarder|Log forwarding agent|Sends selected Windows event logs to the Splunk server.|
|Sysmon|Endpoint monitoring tool|Records detailed system activity, including process creation and network connections.|
|Oracle VirtualBox|Hypervisor|Runs the Windows 10 and Kali Linux virtual machines.|

### SIEM server arrangement

The SIEM server for this lab is an Ubuntu Linux 24.04 virtual machine running Splunk Enterprise. The Windows 10 virtual machine acts as the monitored client, while the Kali Linux virtual machine is available for controlled testing and event generation.

The Ubuntu VM receives the Windows endpoint logs through the Splunk Universal Forwarder. Splunk Enterprise indexes the incoming data and provides the interface used to search and investigate events.

When reproducing the lab, follow the Ubuntu VM setup instructions and use the network addresses configured in your own VirtualBox environment. Do not assume that example IP addresses from screenshots or earlier configurations are still in use.

### Network architecture

The Windows client uses a network connection for internet access and a host-only connection for communication with the SIEM server. The exact adapter configuration and addresses should be taken from the setup notes for the environment being reproduced.

**Network architecture image:** See `Resources/lab-Images/` in this repository.

---

## 3. Prerequisites

Before starting, prepare the following:

|Requirement|Purpose|
|---|---|
|Computer capable of running Linux and virtual machines|Hosts the SIEM and endpoint environment.|
|Ubuntu Linux 24.04 VM|Operating system for Splunk Enterprise and the SIEM server.|
|Oracle VirtualBox|Runs the Windows and Kali virtual machines.|
|Windows 10 VM|Generates endpoint events.|
|Kali Linux VM|Used for controlled security simulations.|
|Splunk Enterprise|Central log collection and investigation platform.|
|Splunk Universal Forwarder|Forwards Windows event logs to Splunk.|
|Sysmon|Provides detailed Windows endpoint telemetry.|
|Windows Event Viewer / PowerShell|Verifies and generates Windows events.|

**Resource note:** Virtual machines can require significant memory and disk space. Adjust VM memory, CPU, and storage to the host's capacity. Avoid running every machine simultaneously if the host cannot support it.

---

## 4. Setup Guide

Follow the setup documents in the order below. Each document contains the detailed commands and configuration steps.

### Step 1 — Prepare the SIEM server

**Folder:** `Documents/Setup Instructions/SIEM Server - Ubuntu Linux/`

1. Create and configure the Ubuntu Linux 24.04 virtual machine in VirtualBox.
2. Review the Ubuntu server setup notes.
3. Install Splunk Enterprise inside the Ubuntu VM.
4. Complete the initial Splunk configuration.
5. Confirm that Splunk Web is accessible from the lab environment.
6. Review the troubleshooting notes if installation or service issues occur.

Relevant documents:

- `1 - Ubuntu VM Set up.md`
- `2 - Splunk Enterprise Installation and Set up.md`
- `3 - Splunk SIEM Configuration.md`
- `SIEM Server Notes.md`
- `Problem and Troubleshoot.md`

### Step 2 — Prepare the Windows client

**Folder:** `Documents/Setup Instructions/Client - Windows 10/`

1. Set up the Windows 10 virtual machine.
2. Configure its network connection to reach the SIEM server.
3. Install and configure Splunk Universal Forwarder.
4. Configure the Windows event logs that should be forwarded.
5. Install and configure Sysmon.
6. Verify that the relevant event logs are being collected.

Relevant documents:

- `1- Windows 10 Client Setup.md`
- `2 - Set up Splunk Universal Forwarder.md`
- `3 - Sysmon Set up.md`
- `Window 10 VM.md`

### Step 3 — Prepare Kali Linux

**Folder:** `Documents/Setup Instructions/Attacker - Kali Linux/`

1. Set up the Kali Linux virtual machine.
2. Review the attacker VM notes.
3. Confirm that the lab network is configured as intended before performing any simulations.

Relevant documents:

- `1 - Kali Linux VM Set up.md`
- `Attacker VM Notes.md`

### Step 4 — Verify log collection

Before starting the experiments:

1. Confirm that Splunk Enterprise is running.
2. Open Splunk Web.
3. Confirm that the Windows Universal Forwarder is connected and forwarding data.
4. Generate a simple test activity on Windows.
5. Check whether the corresponding event appears in Splunk.
6. If the event is missing, review the forwarder configuration, selected input logs, network connectivity, and troubleshooting notes.

The setup guide is available at:

`Documents/Setup Instructions/Set Up Guide.md`

---

## 5. Security Experiments

The experiments are designed to demonstrate common endpoint monitoring and investigation tasks. Complete the setup and log collection verification before attempting them.

|No.|Experiment|Main event / log source|Investigation focus|
|---|---|---|---|
|01|[Process Execution Monitoring](Documents/Experiments/1.%20Process%20Execution%20Monitoring.md)|Sysmon Event ID 1|Identify executed programs, command lines, users, and parent processes.|
|02|[Failed Login Detection Using Splunk](Documents/Experiments/2.%20Failed%20Login%20Detection%20Using%20Splunk.md)|Windows Security Event ID 4625|Investigate unsuccessful authentication attempts.|
|03|[PowerShell Activity Monitoring](Documents/Experiments/3.%20PowerShell%20Activity%20Monitoring.md)|PowerShell Operational Event ID 4104|Examine recorded PowerShell script block activity.|
|04|[Network Connection Monitoring](Documents/Experiments/4.%20Network%20Connection%20Monitoring.md)|Sysmon Event ID 3|Examine network connections, destination addresses, ports, and associated processes.|
|05|[Suspicious Activity Investigation](Documents/Experiments/5.%20Suspicious%20Activity%20Investigation.md)|Windows Security Event ID 4625 and Sysmon Event ID 1|Investigate authentication and process activity together.|

Each experiment document provides its own objective, environment, procedure, event verification, Splunk searches, and investigation notes where documented.

**Important:** Event IDs describe event types, not proof of malicious activity. For example, a failed logon or a process execution can be legitimate. Investigate the surrounding context before deciding that an event is suspicious.

---

## 6. Repository Structure

```
Splunk SIEM Lab/
│
├── Readme.md
│
├── Resources/
│   ├── lab-Images/
│   └── experiment-image/
│
└── Documents/
    │
    ├── Command Dictonary/
    │   ├── Splunk installation.md
    │   ├── Useful Commands in the Splunk Universal Configuration.md
    │   └── Splunk Query.md
    │
    ├── Setup Instructions/
    │   ├── SIEM Server - Ubuntu Linux/
    │   ├── Client - Windows 10/
    │   ├── Attacker - Kali Linux/
    │   └── Set Up Guide.md
    │
    └── Experiments/
        ├── 1. Process Execution Monitoring.md
        ├── 2. Failed Login Detection Using Splunk.md
        ├── 3. PowerShell Activity Monitoring.md
        ├── 4. Network Connection Monitoring.md
        ├── 5. Suspicious Activity Investigation.md
        │
        └── Notes/
            ├── Common Windows Event IDs Encountered by SOC Analysts.md
            └── XML General Reference Table.md
```

### Where to find information

|If you want to...|Start here|
|---|---|
|Install or configure Splunk|`Documents/Setup Instructions/SIEM Server - Ubuntu Linux/`|
|Configure the Windows endpoint|`Documents/Setup Instructions/Client - Windows 10/`|
|Configure the Kali machine|`Documents/Setup Instructions/Attacker - Kali Linux/`|
|Find Splunk commands|`Documents/Command Dictonary/`|
|Find SPL searches|`Documents/Command Dictonary/Splunk Query.md`|
|Follow a practical exercise|`Documents/Experiments/`|
|Understand Windows event IDs|`Documents/Experiments/Notes/Common Windows Event IDs Encountered by SOC Analysts.md`|
|Understand Windows event XML|`Documents/Experiments/Notes/XML General Reference Table.md`|
|View screenshots|`Resources/`|

---

## 7. Reproducing an Experiment

Use this workflow when following an experiment:

1. **Read the objective.** Understand what activity the experiment is intended to monitor.
2. **Check the prerequisites.** Make sure the required service, log source, and Windows auditing configuration are available.
3. **Generate the activity.** Run only the commands or actions described in the experiment.
4. **Verify the event in Windows.** Use Event Viewer to confirm that the endpoint generated the expected event.
5. **Search in Splunk.** Open Search & Reporting and use the SPL query documented in the experiment.
6. **Inspect the event.** Review its timestamp, host, source, event ID, user, process, and other relevant fields.
7. **Record the result.** Save the relevant event details and explain what they mean.

### Splunk search reminders

- Select a time range that includes when the activity was generated.
- Confirm that you are searching the correct index and source.
- Field names can differ depending on the input configuration and event extraction. Use the field names actually present in your events.
- A query returning no results does not automatically mean the activity did not occur. First verify the event in Windows Event Viewer, then check forwarding, indexing, time range, and query conditions.
- Use the exact working searches recorded in each experiment as your starting point.

The command dictionary contains additional Splunk commands and searches.

---

## 8. Safety and Scope

This project is intended for authorized learning in an isolated home laboratory.

- Use test virtual machines and accounts that you control.
- Keep simulations within systems and networks for which you have permission.
- Do not run attack simulations against public systems or other people's devices.
- Take VM snapshots before making major configuration changes.
- Keep the lab network isolated from networks that should not be tested.
- Do not publish passwords, authentication tokens, private keys, personal information, or sensitive log data in the repository.
- Review screenshots and event XML before uploading them to a public GitHub repository. Redact usernames, hostnames, IP addresses, and other identifying information where appropriate.

---

## 9. Notes and Limitations

- This is a beginner learning project and does not represent a production-ready SOC.
- The experiments demonstrate selected Windows and Sysmon events; they do not cover every possible security event or attack technique.
- The presence of an event does not, by itself, establish malicious intent.
- Event availability depends on Windows configuration, audit policies, Sysmon configuration, Universal Forwarder inputs, and the data received by Splunk.
- Some event IDs listed in the reference notes may require additional audit policies or an Active Directory environment. They may not appear on a standalone Windows 10 machine.
- IP addresses, hostnames, timestamps, and other environment-specific values in screenshots or examples may differ when the lab is reproduced.
- The SIEM server is documented as an Ubuntu virtual machine. Readers should follow the VM setup instructions and verify their own VirtualBox network configuration before connecting the Windows client.

---

## 10. Learning Outcomes

After completing the setup and experiments, a learner should have practical introductory experience with:

- Deploying a SIEM platform.
- Forwarding endpoint logs to a central server.
- Collecting endpoint telemetry with Sysmon.
- Searching and filtering Windows events with SPL.
- Recognizing common Windows Security, Sysmon, and PowerShell event types.
- Reviewing event XML and extracting useful information.
- Investigating process execution, authentication failures, PowerShell activity, and network connections.
- Documenting observations in a repeatable investigation workflow.

---

## 11. Acknowledgment

This laboratory was created as a hands-on learning project to develop foundational SIEM and SOC analyst skills through practical configuration, event generation, log analysis, and investigation.

**Start here:** Read `Documents/Setup Instructions/Set Up Guide.md`, prepare the lab environment, verify that Windows events reach Splunk, and then begin with Experiment 01.