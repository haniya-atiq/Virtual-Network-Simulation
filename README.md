# Client-Server Network Implementation

A virtual client-server network built using **VirtualBox** with Windows Server and Windows 11.

---

## 🛠️ Tools
- VirtualBox
- Windows 11
- Windows Server
- Active Directory
- Group Policy
- IIS (FTP + Web Server)

---

## 📌 What I Did

### Phase 1: Basic Setup
- Created 2 Windows 11 VMs
- Configured Internal Network
- Tested connectivity using `ping` ✅

### Phase 2: Server Management
- Set up Windows Server as Domain Controller
- Created users & groups in Active Directory
- Applied Group Policies (blocked CMD, Control Panel)
- Configured FTP server for file sharing
- Configured Web Server (IIS) to host a website

---

## ✅ Results
| Service | Status |
|---------|--------|
| Ping connectivity | ✅ |
| Active Directory | ✅ |
| Group Policy | ✅ |
| FTP Server | ✅ |
| Web Server | ✅ |

---

## 🚀 How to Run
1. Install VirtualBox
2. Create Windows Server & Windows 11 VMs
3. Set network to Internal Network
4. Configure AD, Group Policy, FTP, and IIS on server
5. Join client to domain and test
