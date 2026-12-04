
Note: For the set up follow this sequence.
- Splunk SIEM Server - Ubuntu VM
- Client - Windows 10 VM
- Attacker - Kali Linux VM
****
### **Laboratory Architecture and System Roles**

| Machine / Component                | Role                        | Main Responsibility                                                                     |
| ---------------------------------- | --------------------------- | --------------------------------------------------------------------------------------- |
| **Ubuntu Linux (Virtual Machine)** | SIEM Server                 | Hosts Splunk Enterprise and centralizes security log collection and analysis.           |
| **Windows 10 (Virtual Machine)**   | Client / Monitored Endpoint | Generates system, security, and process activity logs for monitoring.                   |
| **Kali Linux (Virtual Machine)**   | Attacker Machine            | Performs controlled security simulations against the Windows client.                    |
| **Splunk Enterprise**              | SIEM Platform               | Receives, indexes, searches, and analyzes collected security logs.                      |
| **Splunk Universal Forwarder**     | Log Forwarding Agent        | Sends Windows event logs from the client to the Splunk server.                          |
| **Sysmon**                         | Endpoint Monitoring Tool    | Records detailed system activities, including process creation and network connections. |
| **VirtualBox**                     | Hypervisor                  | Hosts and manages the Windows 10 and Kali Linux virtual machines.                       |

****
### Network Architecture

![[Pasted image 20261202123206.png]]

**Note:** the physical machine is temporary use as the SIEM server, but after the lab is completely configure. the configuration of the SIEM server is migrate in the virtual machine

****
### Simplified Project Structure
```
SOC LABORATORY
└── VirtualBox
    ├── Ubuntu Linux (Virtual Machine)
	│   └── SIEM Server
	│       └── Splunk Enterprise
	│
	├── Windows 10 (Virtual Machine)
	│   └── Client / Monitored Endpoint
	│       ├── Sysmon
	│       └── Splunk Universal Forwarder
	│
	├── Kali Linux (Virtual Machine)
	│   └── Attacker Machine
	│       └── Security Simulation Tools
```

****
