# windows-sysmon-threat-detection-lab
A hands-on Windows Sysmon lab for monitoring system activities, investigating security events, and detecting suspicious behaviour.

## Exercise: Network Connection Monitoring (Sysmon Event ID 3)

### Objective
To configure Sysmon to monitor network connections and identify which processes initiate outbound network communication.

### Tools Used
- Windows Server 2022
- Sysmon 15.22
- PowerShell
- SwiftOnSecurity Sysmon Configuration

### Practical Activity
1. Applied the SwiftOnSecurity Sysmon configuration.
2. Opened Microsoft Edge to generate network activity.
3. Used PowerShell's Test-NetConnection command to test an HTTPS connection to example.com.
4. Checked the Sysmon Operational log for Event ID 3.

### Command Used

Test-NetConnection example.com -Port 443

### Findings
Sysmon successfully recorded a network connection initiated by PowerShell.

- Event ID: 3
- Process: powershell.exe
- Protocol: TCP
- Source IP: 10.0.2.15
- Destination IP: 172.66.147.243
- Destination Port: 443
- Connection initiated: True
- User: Administrator

### Security Observation
PowerShell can establish legitimate network connections, but attackers may also misuse it for malicious communication. Event ID 3 provides useful evidence for investigating the process responsible for a connection, its destination, and the network port involved.

### Outcome
Successfully configured Sysmon network connection monitoring and verified that Event ID 3 records outbound network activity.

### Screenshots – Event ID 3: Network Connection

**1. Event ID 3 Event List**

![Sysmon Event ID 3 Event List](screenshots/sysmon-event-id-3-event-list.png)

**2. Network Connection – Process and Source Details**

![Network Connection Top Details](screenshots/sysmon-event-id-3-network-connection-top.png)

**3. Network Connection – Destination Details**

![Network Connection Bottom Details](screenshots/sysmon-event-id-3-network-connection-bottom.png)

## Additional Screenshots and Evidence

### 1. Sysmon Installation and Service Verification

![Sysmon Service Running](screenshots/sysmon-service-running.png)

### 2. Event ID 1 – Process Creation

![Sysmon Event ID 1 Event List](screenshots/sysmon-event-id-1-event-list.png)

![Sysmon Event ID 1 General Details](screenshots/sysmon-event-id-1-general-details.png)

### 3. Notepad Process Investigation

![Notepad Process Creation](screenshots/sysmon-notepad-process-creation.png)

![Notepad Parent Process](screenshots/sysmon-notepad-parent-process.png)

### 4. Paint Process Investigation

![Paint Process Creation](screenshots/sysmon-paint-process-creation.png)

![Paint Parent Process](screenshots/sysmon-paint-parent-process.png)
