# Lab 02 - Windows Administration and Troubleshooting

## Objective
Practice Windows user management, access control, hardware diagnostics, and event log analysis in a simulated IT support environment.

## Lab Environment
- Windows 11
- VirtualBox
- Windows11-Client01

## 1. Local User Account Management

### Screenshot
![Local user accounts](screenshots/local-user-accounts.png)
Created two local user accounts to simulate employee and IT administrator roles.

| Username | Account Type |
|---|---|
| Employee01 | Standard User |
| ITAdmin01 | Administrator |

This exercise demonstrates the principle of least privilege by limiting administrative access to authorized users.

## 2. Access Control and Permission Testing

Verified the current user identity using:

```
whoami
```

Tested administrative privileges using:

```
net session
```

### Standard User Result

```
System error 5 has occurred.

Access is denied.
```

### Elevated Administrator Result

```
There are no entries in the list.
```

### Findings
The standard user could not execute the administrative command. The administrator account also required an elevated Command Prompt to successfully execute it.

This demonstrated the difference between administrator account membership and elevated process privileges through User Account Control (UAC).

## 3. Hardware and Driver Diagnostics

Opened Device Manager using:

```
devmgmt.msc
```

Tasks performed:
- Inspected hardware categories.
- Checked for device warning indicators.
- Reviewed network adapter properties and driver management options.

### Findings
No visible device warning indicators were present.

## 4. Event Log Analysis
### Screenshot
![Event Viewer analysis](screenshots/event-viewer-10024.png)

Opened Event Viewer using:

```
eventvwr.msc
```

Identified the following Windows event:

| Field | Details |
|---|---|
| Source | Search |
| Event ID | 10024 |
| Process ID | 5612 |
| Issue | Windows Search filter host stopped responding and was terminated. |

### Troubleshooting
Tested Windows Search functionality by searching for applications through the Start menu.

### Result
Windows Search was functioning normally. No immediate repair was necessary. The event was documented for future monitoring.

## 5. Virtual Machine Troubleshooting

### Issue
The virtual machine became unresponsive to keyboard input during user account configuration.

### Resolution
Restarted the virtual machine.

### Verification
Confirmed that Windows was responsive and successfully resumed account management exercises.

The underlying cause was not confirmed.

## Skills Demonstrated
- Windows user account administration
- Principle of least privilege
- User Account Control (UAC)
- Command-line troubleshooting
- Device Manager
- Event Viewer
- System diagnostics
- Technical documentation

## Status
Completed - December 18, 2026
