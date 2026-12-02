
## **SOC Analyst Incident Investigation Lab**

### **Project Implementation Checklist**

**Project Objective:**

Build a home-based SOC analyst laboratory using Splunk, Windows 10, and Kali Linux to simulate security events, collect system logs, detect suspicious activities, and perform incident investigations.

#### **Phase 1: SIEM Server Setup (Ubuntu)**
- Download Splunk Enterprise for Linux.
- Install Splunk on Ubuntu.
- Create Splunk administrator account.
- Start and enable Splunk service.
- Access Splunk Web through the browser.
- Verify Splunk installation.
- Configure Splunk Free license.

#### **Phase 2: Windows 10 Virtual Machine Setup**
- Create Windows 10 virtual machine using VirtualBox.
- Allocate RAM and CPU resources.
- Install Windows 10.
- Configure Windows network settings.
- Install Sysmon.
- Configure Sysmon event logging.
- Verify Windows Event Logs.

#### **Phase 3: Windows Log Forwarding to Splunk**
- Download Splunk Universal Forwarder for Windows.
- Install Splunk Universal Forwarder.
- Configure Splunk receiving port.
- Configure Windows log inputs.
- Establish communication between Windows and Splunk.
- Verify Windows logs are received by Splunk.
- Test log collection and indexing.

#### **Phase 4: Kali Linux Virtual Machine Setup**
- Create Kali Linux virtual machine using VirtualBox.
- Allocate RAM and CPU resources.
- Install Kali Linux.
- Configure virtual network settings.
- Verify network connectivity with Windows 10.
- Verify communication within the isolated lab network.

#### **Phase 5: Security Event Simulation**
- Perform network reconnaissance using Kali Linux.
- Generate authentication-related security events.
- Simulate suspicious process execution.
- Generate network-related security events.
- Record simulation activities and timestamps.
- Verify simulated activities appear in Splunk.

#### **Phase 6: Security Monitoring and Detection**
- Explore Splunk Search & Reporting.
- Learn basic Splunk Processing Language (SPL).
- Search and filter collected Windows logs.
- Identify suspicious activities.
- Investigate Windows Event IDs.
- Correlate related security events.
- Map identified activities to MITRE ATT&CK.
- Document detection findings.

#### **Phase 7: Incident Investigation and Reporting**
- Identify the suspected security incident.
- Establish the incident timeline.
- Identify affected systems.
- Analyze relevant security logs.
- Identify indicators of compromise (IOCs), if applicable.
- Determine the possible attack technique.
- Document investigation evidence.
- Prepare incident investigation report.
- Provide recommended mitigation and remediation actions.
    

#### **Phase 8: Project Documentation and Portfolio**
- Document laboratory architecture.
- Document virtual machine specifications.
- Document installation procedures.
- Record commands and configurations.
- Include relevant screenshots.
- Document troubleshooting procedures.
- Include Splunk search queries used during investigations.
- Include incident investigation reports.
- Organize project files and documentation.
- Publish the completed project on GitHub.