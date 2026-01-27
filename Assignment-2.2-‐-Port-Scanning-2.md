make it so i can copy this into my wiki please6:45 PM# Nmap Scanning Reference Guide

## Table of Contents
1. Basic Scanning
2. Port Specification
3. Service Detection
4. OS Detection & Aggressive Scanning
5. NSE Scripts
6. Common Use Cases
7. Tips & Best Practices

---

## 1. Basic Scanning

### Simple Host Scan
sudo nmap <IP_ADDRESS>
- Scans the 1000 most common ports
- Requires sudo for SYN scan (faster and more reliable)

**Example:**
sudo nmap 10.0.17.43

---

## 2. Port Specification

### Scan Specific Port
sudo nmap <IP_ADDRESS> -p <PORT>
**Example:**
sudo nmap 10.0.17.43 -p 3389

### Scan Port Range
sudo nmap <IP_ADDRESS> -p <START>-<END>
**Example:**
sudo nmap 10.0.17.43 -p 1-6000

### Scan Multiple Specific Ports
sudo nmap <IP_ADDRESS> -p <PORT1>,<PORT2>,<PORT3>
**Example:**
sudo nmap 10.0.17.43 -p 135,139,445,3389,5040

### Scan All Ports
sudo nmap <IP_ADDRESS> -p-
- Scans all 65,535 TCP ports (takes much longer)

---

## 3. Service & Version Detection

### Version Detection (-sV)
sudo nmap -sV <IP_ADDRESS> -p <PORTS>
- Probes open ports to determine service and version information
- Provides detailed application version numbers
- Takes longer than basic scans

**Example:**
sudo nmap -sV 10.0.17.43 -p 3389

**Output Example:**
PORT     STATE SERVICE       VERSION
3389/tcp open  ms-wbt-server Microsoft Terminal Services

**Use Cases:**
- Identifying vulnerable software versions
- Confirming expected services
- Gathering reconnaissance information

---

## 4. OS Detection & Aggressive Scanning

### Aggressive Scan (-A)
sudo nmap -A <IP_ADDRESS> -p <PORTS>

**What -A includes:**
- OS detection (-O)
- Version detection (-sV)
- Script scanning (-sC) - runs default NSE scripts
- Traceroute (--traceroute)

**Example:**
sudo nmap -A 10.0.17.43 -p 135,139,445,3389,5040

**Output Highlights:**
- SMB/NetBIOS information (computer name, workgroup, OS version)
- RDP certificate and system details
- Security configurations (message signing, authentication)
- Traceroute path to target

**Warning:** 
- Much slower than basic scans
- More intrusive and detectable
- May trigger security alerts

---

## 5. NSE Scripts

### Common Scripts Run with -A

#### rdp-ntlm-info
Extracts information from RDP (port 3389):
- Target name
- NetBIOS domain and computer name
- DNS names
- Windows version (Product_Version)
- System time

#### smb-os-discovery
Gathers SMB information (port 445):
- OS version
- Computer name
- Workgroup/domain
- System time

#### smb-security-mode
Checks SMB security settings:
- Message signing status
- Authentication level
- Account used for enumeration

#### nbstat
NetBIOS information (port 139):
- NetBIOS names
- Workgroup information
- MAC address

---

## 6. Common Use Cases

### Scanning Remote Desktop (RDP)
Check if RDP is open
sudo nmap 10.0.17.43 -p 3389
Get detailed RDP information
sudo nmap -A 10.0.17.43 -p 3389

### Scanning File Sharing Services
Check SMB/NetBIOS ports
sudo nmap 10.0.17.43 -p 135,139,445
Get detailed SMB information
sudo nmap -A 10.0.17.43 -p 135,139,445

### Quick Network Reconnaissance
Scan common ports with version detection
sudo nmap -sV 10.0.17.43 -p 1-6000

### Comprehensive Host Assessment
Full aggressive scan on discovered ports
sudo nmap -A 10.0.17.43 -p 135,139,445,3389,5040

---

## 7. Tips & Best Practices

### Port States
- **open** - Service is actively accepting connections
- **closed** - Port is accessible but no service listening
- **filtered** - Firewall blocking the probe (no response)

### Performance Tips
- Use specific port ranges instead of scanning all ports
- Use -sV only when you need version info (it's slower)
- Use -A sparingly (very slow and intrusive)
- Scan discovered open ports specifically for detailed info

### Firewall Considerations
- Windows Firewall may block scans, showing ports as "filtered"
- "File and Printer Sharing" must be enabled to see SMB ports (135, 139, 445)
- Network profile (Private vs Public) affects which ports are accessible

### Comparing Scan Results
Always compare scans before/after configuration changes:
Before enabling file sharing
sudo nmap 10.0.17.43 -p 1-6000
After enabling file sharing
sudo nmap 10.0.17.43 -p 1-6000

### Common Windows Ports
- **135** - Microsoft RPC
- **139** - NetBIOS Session Service
- **445** - SMB/CIFS (File Sharing)
- **3389** - Remote Desktop Protocol (RDP)
- **5357** - WSDAPI (Web Services for Devices)
- **5985** - WinRM HTTP (Windows Remote Management)

---

## Command Summary Table

| Flag | Purpose | Speed | Intrusiveness |
|------|---------|-------|---------------|
| (none) | Basic scan | Fast | Low |
| -p | Specify ports | Varies | Low |
| -sV | Version detection | Medium | Medium |
| -A | Aggressive (OS, version, scripts, traceroute) | Slow | High |
| -sC | Run default scripts | Medium | Medium |
| -O | OS detection | Medium | Medium |

---

## Lab Examples from Course

### Lab: Remote Desktop Scanning
Basic RDP check
sudo nmap 10.0.17.43 -p 3389
RDP with version info
sudo nmap -sV 10.0.17.43 -p 3389
Full RDP analysis
sudo nmap -A 10.0.17.43 -p 3389

### Lab: File Sharing Discovery
Scan for file sharing ports (before enabling)
sudo nmap 10.0.17.43 -p 1-6000
Enable File and Printer Sharing on Windows
Set-NetFirewallRule -DisplayGroup "File and Printer Sharing" -Enabled True -Profile Any
Rescan to see newly exposed ports
sudo nmap 10.0.17.43 -p 1-6000
Version scan on discovered ports
sudo nmap -sV 10.0.17.43 -p 135,139,445,3389,5040
Aggressive scan for detailed information
sudo nmap -A 10.0.17.43 -p 135,139,445,3389,5040

### Lab Results Summary
**Before File Sharing:**
- Only port 3389 open (RDP)
- 5999 ports filtered

**After File Sharing:**
- Port 135 (Microsoft RPC)
- Port 139 (NetBIOS Session)
- Port 445 (SMB/CIFS)
- Port 3389 (RDP)
- Port 5040 (Unknown)

---

## Enabling Remote Desktop on Windows 10

### GUI Method
1. Right-click Start → Settings
2. System → Remote Desktop
3. Toggle "Enable Remote Desktop" to On
4. Click Confirm

### PowerShell Method
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

### Command Prompt Method
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f
netsh advfirewall firewall set rule group="remote desktop" new enable=Yes

---

## Connecting via RDP from Kali

### Install xfreerdp3
sudo apt update
sudo apt install freerdp3-x11

### Connect to Windows
xfreerdp3 /v:<WINDOWS_IP> /u:<USERNAME> /p:<PASSWORD>

**Example:**
xfreerdp3 /v:10.0.17.43 /u:administrator /cert:ignore

**Useful Options:**
- /size:1280x720 - Set resolution
- /cert:ignore - Ignore certificate warnings
- /f - Fullscreen mode

---

## Troubleshooting

### Ports Show as Filtered
**Problem:** Scan shows ports as "filtered" instead of "open"

**Solutions:**
1. Verify Windows Firewall allows the service
2. Check network profile (Private vs Public)
3. Temporarily disable firewall to test:
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
4. Re-enable after testing:
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True

### File Sharing Not Visible
**Problem:** Ports 135, 139, 445 not showing as open

**Solutions:**
1. Enable File and Printer Sharing:
Set-NetFirewallRule -DisplayGroup "File and Printer Sharing" -Enabled True -Profile Private
2. Set network to Private:
Set-NetConnectionProfile -NetworkCategory Private
3. Verify services are running:
Get-Service | Where-Object {$_.Name -in @('FDResPub','fdPHost','LanmanServer')}
4. Restart Windows

---

## Additional Resources

### Nmap Services File
View port/service mappings:
cat /usr/share/nmap/nmap-services | grep <PORT>

**Example:**
cat /usr/share/nmap/nmap-services | grep 3389

### Official Documentation
- Nmap Official Site: https://nmap.org
- NSE Script Documentation: https://nmap.org/nsedoc/
- Nmap Book: https://nmap.org/book/

---

## Notes
- Date Created: January 27, 2026
- Lab: Nmap Service 
- Target: Windows 10 System (10.0.17.43)