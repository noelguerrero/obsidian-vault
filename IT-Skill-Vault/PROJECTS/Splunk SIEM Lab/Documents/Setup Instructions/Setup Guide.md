This guide explains the order in which to build the lab, the role of each virtual machine, and the checks to complete before moving to the security experiments.

Follow the setup sequence below:

1. **SIEM Server — Ubuntu Linux VM**
2. **Client — Windows 10 VM**
3. **Attacker / Testing Machine — Kali Linux VM**

The SIEM server in this project is an **Ubuntu Linux virtual machine running Splunk Enterprise**. The Windows 10 VM is the monitored endpoint. The Kali Linux VM is used for controlled testing and event generation.

---

## 1. Lab Architecture and System Roles

|Machine / Component|Role|Main responsibility|
|---|---|---|
|**Ubuntu Linux VM**|SIEM Server|Hosts Splunk Enterprise and receives forwarded Windows event logs.|
|**Windows 10 VM**|Client / Monitored Endpoint|Generates system, security, and process activity for monitoring.|
|**Kali Linux VM**|Attacker / Testing Machine|Used for controlled security simulations and test activity against the lab client.|
|**Splunk Enterprise**|SIEM Platform|Receives, indexes, searches, and analyzes collected security events.|
|**Splunk Universal Forwarder**|Log Forwarding Agent|Collects selected Windows Event Logs and forwards them to the Ubuntu SIEM server.|
|**Sysmon**|Endpoint Monitoring Tool|Records detailed Windows activity, including process creation and selected network, DNS, file, and registry events, according to its configuration.|
|**VirtualBox**|Hypervisor|Creates and runs the Ubuntu, Windows, and Kali virtual machines.|

### Simplified architecture

```
SOC LABORATORY
└── VirtualBox
    ├── Ubuntu Linux VM
    │   └── SIEM Server
    │       └── Splunk Enterprise
    │
    ├── Windows 10 VM
    │   └── Client / Monitored Endpoint
    │       ├── Sysmon
    │       └── Splunk Universal Forwarder
    │
    └── Kali Linux VM
        └── Attacker / Testing Machine
            └── Security Testing Tools
```

### How the components work together

1. Sysmon records selected activity on the Windows 10 endpoint.
2. Windows also produces native System and Security event logs.
3. The Splunk Universal Forwarder on Windows collects the configured event-log channels.
4. The Universal Forwarder sends the events to the receiving port configured in Splunk Enterprise on Ubuntu.
5. Splunk Enterprise indexes the events in the `main` index.
6. The analyst searches the events in Splunk Web and investigates the activity.

Kali is a separate testing machine. Use it only for authorized, controlled activity within this isolated lab.

---

## 2. Network Setup

The Windows client setup documented for this project uses two network adapters:

|Adapter|Windows 10 VM setting|Purpose|
|---|---|---|
|Adapter 1|NAT Network|Internet access for downloads and updates.|
|Adapter 2|Host-only Adapter|Communication with the other lab machines over the private lab network.|

The Kali VM setup also documents two adapters:

|Adapter|Kali Linux VM setting|Purpose|
|---|---|---|
|Adapter 1|NAT Network|Internet access for downloads and updates.|
|Adapter 2|Host-only Adapter|Communication with the other lab machines over the private lab network.|

Configure the Ubuntu SIEM VM so that the Windows client can reach its Splunk receiving service over the lab's private network. Use the actual host-only network name and IP addresses configured in your own VirtualBox environment.

**Important network checks**

- The Ubuntu, Windows, and Kali VMs must use the same host-only network if they are expected to communicate directly over that network.
- Do not copy an IP address from an example or screenshot without checking the current address assigned to your VM.
- The Windows Universal Forwarder must point to the Ubuntu VM's reachable lab-network IP address, followed by port `9997`.
- The Ubuntu VM must have Splunk receiving configured on port `9997`.
- NAT and host-only addresses serve different purposes. Use the Ubuntu VM's host-only/reachable lab address for the Windows forward-server destination, not an unrelated NAT or host address.

To inspect an Ubuntu VM's addresses, run:

```
ip addr
```

To inspect the Windows network configuration, run:

```
ipconfig /all
```

To test reachability from Windows, run:

```
ping <Ubuntu_VM_Lab_IP>
```

Replace `<Ubuntu_VM_Lab_IP>` with the actual address of the Ubuntu VM on the private lab network. A ping failure does not by itself prove that Splunk forwarding is broken; ICMP may be blocked. The receiving-port and forwarding checks later in this guide are also required.

---
