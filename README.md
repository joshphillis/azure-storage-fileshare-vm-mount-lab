# azure-storage-fileshare-vm-mount-lab

# 📁 Azure File Share Lab — Windows VM Integration

This lab demonstrates configuring Azure Storage with an SMB-based File Share, deploying a secure Windows Virtual Machine, and mounting the file share via PowerShell. It showcases secure access control, network configuration, and file visibility from within the VM.

## 🎯 Objectives

- Create an Azure Storage Account and file share tiered for hot access
- Upload sample data to the file share
- Provision a secure Windows Server 2022 VM with custom networking
- Configure RDP access via NSG inbound rule
- Mount the Azure File Share to the VM using PowerShell
- Validate file visibility from the mounted drive

---

## 🧰 Lab Components

| Resource                | Value                                   |
|------------------------|-----------------------------------------|
| Resource Group          | `rg_eastus_262385_1_174043153759`       |
| Storage Account         | `mystoragejoshphillis`                  |
| File Share Name         | `myfile123` (Hot tier)                  |
| Virtual Machine Name    | `myWhizlabsVM1`                         |
| VM Image                | Windows Server 2022 Datacenter Gen2     |
| NSG Inbound Rule        | Port 3389 (RDP) with Priority 100       |
| Authentication          | Username: `localadmin`, Password: `<your-password-here>` |

---

## 🛠️ VM Deployment Highlights

- VM provisioned with **no public inbound ports by default**
- Boot diagnostics: **Disabled**
- NSG inbound rule created manually:
  - Source: Internet  
  - Destination Port: `3389`  
  - Action: Allow  
  - Name: `myport_3389`

## 🔗 File Share Mount via PowerShell

1. Azure portal generates the mounting script
2. Script copied to Windows Notepad
3. Script executed from VM PowerShell (run as admin)
4. Drive mounted (e.g., `Z:`)  
5. Verified via `dir` — uploaded document visible

## ✅ Validation Results

- Azure File Share successfully linked to VM
- File visible in Windows PowerShell session
- Lab status: **Passed**
- Resource group deleted after validation

## 🧠 Key Concepts Demonstrated

- Azure Storage Account and File Share setup
- Windows VM configuration with secure access
- NSG rule management for remote access
- PowerShell integration with Azure file storage
- Hands-on exposure to file-level cloud resource management

## 🔖 Recommended Tags

`azure-storage` `file-share` `windows-vm` `powershell` `nsg` `rdp` `hot-tier` `cloud-lab` `storage-account` `azure-portal`

## 🙌 Author

**Joshua Phillis**  
Cloud engineer specializing in secure multi-cloud workflows, infrastructure provisioning, and technical documentation.  

