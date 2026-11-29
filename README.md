# -SOC-06- Privilege-Escalation-Attempt

This investigation continues directly from **SOC-05 - Lateral Movement via WinRM**.
During SOC-05, the threat actor established a WinRM session on `WLAB01`, executed remote commands, created files, and attempted to reuse the compromised credentials to pivot to `DC02`. Authorization controls blocked the pivot. Following the unsuccessful movement to `DC02`, the threat actor continued operating from the existing foothold on `WLAB01` and began evaluating account privileges, group memberships, and potential privilege-escalation paths within the Windows Active Directory environment.

### Lab Environment

- Kali Linux: 10.161.170.22
- Windows 11 endpoint: WLAB01
- Active Directory domain: dct\-ltd.com
- Security Onion SIEM
- Elastic Agent installed

### Incident Summary

This investigation continues directly from **SOC-05 - Lateral Movement via WinRM**.
During SOC-05, the threat actor successfully used compromised domain credentials to establish a remote WinRM session on `WLAB01`, execute discovery commands, and create files and directories on the endpoint.
The threat actor subsequently attempted to reuse the same credentials to pivot to `DC02`. The connection reached the target but was denied due to authorization restrictions, preventing additional lateral movement.
Following the blocked pivot, the threat actor continued operating through the established WinRM session on `WLAB01` and began evaluating possible privilege-escalation paths.

### Attack Timeline

- 2023\11\29 \- 11:38 UTC\-6 \- Remote WinRM session established on WLAB01
- 2023\11\29 \- 11:38 UTC\-6  \- Windows Remote Management provider launched (wsmprovhost.exe)
- 2023\11\29 \- 11:39 UTC\-6 \- Current user context identified (whoami.exe)
- 2023\11\29 \- 11:39 UTC\-6 \- Assigned privileges enumerated (whoami /priv)
- 2023\11\29 \- 11:40 UTC\-6 \- Local Administrators group queried (net.exe)
- 2023\11\29 \- 12:02 UTC\-6 \- Domain account information requested (net user /domain victim.user)
- YYYY\-MM\-DD \- HH:MM:SS UTC\-6 \- Domain request blocked with System Error 5 \- Access is denied
- YYYY\-MM\-DD \- HH:MM:SS UTC\-6 \- SOC investigation initiated

Replace the placeholder dates and times with the timestamps recorded in Elastic.

### Investigation Findings

- **Source IP:** 10.161.170.22
- **Compromised account:** victim.user
- **Target host:** WLAB01
- **Domain:** dct\-ltd.com
- **Logon type:** 3 \- Network Logon
- **Remote\-access method:** Evil\-WinRM
- **WinRM process:** wsmprovhost.exe
- **Domain\-query result:** System Error 5 \- Access is denied

### Observations

- A remote WinRM session was established using valid credentials.
- The current user context and assigned privileges were enumerated.
- Local and domain group information was queried.
- The compromised account attempted to retrieve domain account information.
- The request reached the domain controller but was denied due to insufficient authorization.
- No elevated administrative token or additional privilege was obtained.
- No evidence of successful privilege escalation was identified.
- Existing authorization controls restricted the compromised account's access.

### Evidence

#### Remote WinRM Session

Include a screenshot showing the Evil\-WinRM session established as victim.user.
<img width="1896" height="900" alt="EvilRm initial" src="https://github.com/user-attachments/assets/e38838c4-42bb-4e94-a06f-cde90d93cfa8" />

#### Privilege Enumeration
<img width="1723" height="881" alt="Whoami-Priv" src="https://github.com/user-attachments/assets/d92c86bd-b8da-4635-84e1-4934707a16e7" />
<img width="1901" height="873" alt="Whoami-group" src="https://github.com/user-attachments/assets/a7398485-52a3-453e-a7b9-34b115d4ed81" />

#### Local Administrator Enumeration
<img width="1870" height="628" alt="LocalGroup Admin" src="https://github.com/user-attachments/assets/2759cd85-5436-4396-9144-39f34a3bdfee" />

#### Domain user Enumeration
<img width="1887" height="759" alt="NetDomain" src="https://github.com/user-attachments/assets/729dfcd2-7cbd-46b6-95bb-5be28b178358" />

#### Failure enumeration
<img width="860" height="90" alt="Failure" src="https://github.com/user-attachments/assets/e1e5167b-5859-4549-9f30-44ae6476874a" />


### MITRE ATT&CK Mapping

- **Valid Accounts:** T1078
    - The compromised account was used to establish the remote session.
- **Windows Remote Management:** T1021.006
    - WinRM was used to access and execute commands on WLAB01.
- **System Owner/User Discovery:** T1033
    - whoami.exe was used to identify the current user context.
- **Permission Groups Discovery: Local Groups:** T1069.001
    - The local Administrators group was queried.
- **Permission Groups Discovery: Domain Groups:** T1069.002
    - Domain group memberships were enumerated.
- **Account Discovery: Domain Account:** T1087.002
    - The attacker attempted to query the domain account victim.user.

### Mapping Qualification

No confirmed privilege\-escalation technique was observed.

The evidence supports account, group, and privilege discovery performed while the threat actor searched for a possible escalation path. The activity should therefore be documented as a **privilege\-escalation attempt or reconnaissance**, not as successful privilege escalation.

### Impact Assessment

The threat actor successfully used compromised credentials to establish a remote WinRM session and perform privilege\-related enumeration on WLAB01.

The account attempted to query information from the Active Directory domain, but the operation was blocked with System Error 5 \- Access is denied. This indicates that the compromised account lacked the authorization required to complete the requested domain action.


**Severity: High**

The incident remains High severity because unauthorized remote access and privilege reconnaissance were confirmed. However, authorization controls prevented the observed domain operation from succeeding.

### Recommendations

- Review membership in Remote Management Users, local Administrators, and domain privileged groups.
- Enforce least\-privilege access for domain and local accounts.
- Require MFA for administrative and remote\-access workflows where supported.
- Monitor wsmprovhost.exe spawning utilities such as whoami.exe and net.exe.
- Alert on unusual local or domain group\-enumeration activity.
- Investigate repeated Access is denied results associated with remote administrative sessions.
- Limit ports 5985 and 5986 to approved management networks.
- Review the domain controller's authentication and authorization events for activity associated with victim.user.

### Lessons Learned

This investigation demonstrated that privilege-escalation activity may begin with account, permission, and group discovery rather than an immediate exploitation attempt.

WinRM-specific telemetry, particularly wsmprovhost.exe and its child processes, provided important evidence connecting the enumeration commands to the remote session.
The failed domain query showed that an unsuccessful attacker action can still reveal intent. Although the request did not result in elevated access, the command demonstrated that the threat actor was evaluating domain permissions and searching for an escalation path.

The Access is denied result also validated the effectiveness of least-privilege controls. The compromised account could access WLAB01 and perform limited enumeration, but existing authorization restrictions prevented further domain-level access.

This investigation reinforced the importance of distinguishing between:

- Privilege enumeration
- Attempted privilege escalation
- Confirmed privilege escalation

### ServiceNow Ticket

[View the SOC\-06 ServiceNow\-style ticket](https://cr.m365copilotapp.svc.cloud.microsoft/hwav2/chat/conversation/ServiceNow_Ticket.md)

### Incident Report

[View the SOC\-06 incident report](https://cr.m365copilotapp.svc.cloud.microsoft/hwav2/chat/conversation/Incident_Report.md)

