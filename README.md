# EnableRDPForPTH 

A lightweight C utility that enables **Pass-the-Hash (PtH)** authentication over **Remote Desktop Protocol (RDP)** by remotely configuring a Windows host for **Restricted Admin Mode**.

The tool connects to the remote Windows Service Control Manager, ensures the `RemoteRegistry` service is available, starts it if necessary, and modifies the required registry key to enable Restricted Admin login support.

---

## Features

- Written in pure C
- Remote Service Control Manager interaction
- Enables and starts the `RemoteRegistry` service
- Modifies the registry remotely
- Enables RDP Restricted Admin Mode

---

## How It Works

The tool performs the following actions on the target host:

1. Connects to the remote Service Control Manager (SCM)
2. Opens the `RemoteRegistry` service
3. Sets the service startup type to `SERVICE_DEMAND_START`
4. Starts the `RemoteRegistry` service
5. Connects to the remote registry
6. Creates or modifies the following registry value:

```text
HKLM\SYSTEM\CurrentControlSet\Control\Lsa\DisableRestrictedAdmin
```

7. Sets the value to:

```text
DWORD = 0
```

This enables **Restricted Admin Mode**, allowing RDP authentication using NTLM hashes instead of plaintext credentials.

---

## Usage

Example:

```powershell
.\EnableRDPFor.exe IP/FQDN
```

---

## Notes

- Administrative privileges on the remote host are required
- This tool can be combined with mimikatz's sekurlsa::pth module to perform its intended behaviour abusing PTH authentication.

---

## PoC

![Restricted Admin Mode Disabled on Remote Machine](includes/initialissue.png)
![Restricted Admin Mode Disabled on Remote Machine](includes/solved.png)
