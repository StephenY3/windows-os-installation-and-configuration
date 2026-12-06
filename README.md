# Windows OS Installation and Configuration Labs

**Practical CompTIA A+ training portfolio | Windows 11, Hyper-V and Ubuntu Linux**

This repository documents 14 guided lab activities completed in an ACI Learning virtual lab environment. The work covers operating system installation and recovery, virtual storage, Windows administration, user profiles, backup and restoration, device drivers, network configuration, and Ubuntu Linux.

The screenshots are selected evidence from the lab activities. They show the configuration steps and results captured during the exercises. This is a training portfolio, not evidence of production IT administration or commercial service-desk employment.

## Lab activities

### 1. Install Windows 11 from installation media

**Objective:** Install Windows 11 in a Hyper-V virtual machine and review the key installation stages.

**Work completed:** Started the Windows 11 virtual machine, selected installation language and edition, selected the available unallocated virtual disk, and monitored the installation process.

**Evidence:** Hyper-V VM, language setup, Windows edition selection, disk selection and installation progress.

![Hyper-V virtual machine](screenshots/01-hyperv-windows11-vm.png)
![Windows 11 language setup](screenshots/02-windows11-language-setup.png)
![Windows 11 edition selection](screenshots/03-windows11-edition-selection.png)
![Windows 11 disk selection](screenshots/04-windows11-disk-selection.png)
![Windows 11 installation progress](screenshots/05-windows11-installation-progress.png)

### 2. Break the Windows 11 installation

**Objective:** Explore the effect of changing permissions on a critical Windows system file in a controlled virtual machine.

**Work completed:** Located `ntoskrnl.exe` in `C:\Windows\System32`, inspected its properties and security permissions, examined advanced ownership and permission settings, changed permissions as directed by the lab, and deleted the file as part of the exercise.

**Evidence:** File properties, security permissions, advanced security settings, permission editing and the deletion confirmation.

![System file properties](screenshots/06-system-file-properties.png)
![System file permissions](screenshots/07-system-file-security-permissions.png)
![Advanced security settings](screenshots/08-advanced-security-settings.png)
![Editing file permissions](screenshots/09-editing-file-permissions.png)
![System file deletion confirmation](screenshots/10-system-file-deletion-confirmation.png)

### 3. Restore Windows 11

**Objective:** Recover Windows after the deliberate removal of a critical system file.

**Work completed:** Entered Windows Recovery Environment after Automatic Repair failed, navigated the troubleshooting options, selected Reset this PC, chose to keep personal files, selected Cloud download, and monitored the reset process until Windows reached the sign-in screen.

**Evidence:** Automatic Repair failure, recovery options, troubleshooting menu, reset options, reinstall method, reset progress and recovered sign-in screen.

![Automatic Repair failure](screenshots/11-automatic-repair-failure.png)
![Recovery options](screenshots/12-windows-recovery-options.png)
![Troubleshooting menu](screenshots/13-windows-troubleshooting-menu.png)
![Reset options](screenshots/14-reset-pc-options.png)
![Reinstallation method](screenshots/15-windows-reinstallation-method.png)
![Reset progress](screenshots/16-windows-reset-progress.png)
![Recovered Windows login](screenshots/17-recovered-windows-login.png)

### 4. Create an additional virtual hard drive

**Objective:** Add virtual storage to an existing Windows 11 virtual machine using Hyper-V.

**Work completed:** Opened the VM hardware settings, added a virtual hard drive, specified its name and location, and configured a dynamically expanding VHDX with a maximum capacity of 20 GB before attaching it to the VM.

**Evidence:** Adding the disk, specifying its location, reviewing the disk configuration and confirming that it is attached.

![Adding virtual hard drive](screenshots/18-adding-virtual-hard-drive.png)
![Virtual disk location](screenshots/19-virtual-disk-location.png)
![Virtual disk configuration](screenshots/20-virtual-disk-configuration-summary.png)
![Virtual disk attached](screenshots/21-virtual-hard-drive-attached.png)

### 5. Manage the new drive

**Objective:** Initialise and configure the additional virtual disk using Windows Disk Management.

**Work completed:** Initialised the 20 GB disk using MBR, identified unallocated space, created a simple volume, assigned drive letter `E:`, and formatted the volume as NTFS with the label `Test Disk`.

**Evidence:** Disk initialisation, unallocated space, volume creation, drive-letter assignment, formatting and completed disk configuration.

![Initialising disk](screenshots/22-initialising-new-disk.png)
![Unallocated disk space](screenshots/23-unallocated-disk-space.png)
![Creating simple volume](screenshots/24-creating-simple-volume.png)
![Assigning drive letter](screenshots/25-assigning-drive-letter.png)
![Formatting volume](screenshots/26-formatting-new-volume.png)
![Completed disk configuration](screenshots/27-completed-disk-configuration.png)

### 6. Run a PC health check

**Objective:** Review Windows' built-in device health report.

**Work completed:** Opened Windows Security and reviewed Device Performance & Health. The captured report showed no issues for the displayed Windows Time service, storage capacity, and apps/software categories.

**Evidence:** Windows Device Performance & Health report.

![Windows device health report](screenshots/28-windows-device-health-report.png)

### 7. Configure internet access

**Objective:** Practise configuring IPv4 and DNS settings on a Windows network adapter using PowerShell.

**Work completed:** Used `New-NetIPAddress` to configure a static address (`192.168.0.20/24`) and default gateway (`192.168.0.250`), then used `Set-DnsClientServerAddress` to set DNS to `1.1.1.1`.

**Commands used:**

```powershell
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 192.168.0.20 -PrefixLength 24 -DefaultGateway 192.168.0.250
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 1.1.1.1
```

**Result:** The network configuration was completed successfully. The screenshots capture the configuration steps before the final result was displayed, so the absence of a success message in an individual screenshot does not mean the task failed.

**Evidence:** Static IP command, configuration output and DNS command.

![Static IP command](screenshots/29-configuring-static-ip-address.png)
![Static IP output](screenshots/30-static-ip-configuration-output.png)
![DNS configuration](screenshots/31-configuring-dns-server.png)

### 8. Update device drivers

**Objective:** Use Device Manager to identify a device and check for an available driver update.

**Work completed:** Located the Microsoft Hyper-V Video adapter under Display adapters, opened Update driver, selected automatic driver search, and reviewed the result. Windows reported that the best drivers for the device were already installed; no new driver installation is claimed.

**Evidence:** Device Manager, driver update option, driver search choices and update result.

![Display adapter](screenshots/32-identifying-display-adapter.png)
![Update driver option](screenshots/33-accessing-driver-update.png)
![Driver search options](screenshots/34-driver-search-options.png)
![Driver update result](screenshots/35-driver-update-result.png)

### 9. Create a new user profile

**Objective:** Create a separate local Windows user account.

**Work completed:** Opened Accounts > Other users, started the add-account process, created the local account `Student2`, and verified that it appeared in the Other users list.

**Evidence:** Opening account settings, creating the local account and verifying the new account.

![Opening user account settings](screenshots/36-opening-user-account-settings.png)
![Creating local user](screenshots/37-creating-local-user.png)
![Verifying new user](screenshots/38-verifying-new-user.png)

### 10. Log in to the new account

**Objective:** Observe the first sign-in and initial profile setup process for the new local account.

**Work completed:** Selected the new `Student2` account from the Windows sign-in screen, observed Windows preparing the user environment, and proceeded through the initial privacy configuration.

**Evidence:** Account selection, initial profile setup, privacy configuration and Student2 sign-in screen. The selected screenshots do not include a clear post-login desktop, so this repository does not claim that a desktop screenshot was captured.

![Account selection](screenshots/39-windows-account-selection.png)
![Initial profile setup](screenshots/40-initial-user-profile-setup.png)
![Privacy configuration](screenshots/41-user-privacy-configuration.png)
![Student2 sign-in](screenshots/42-student2-sign-in.png)

### 11. Back up a user profile

**Objective:** Explore folder sharing and configure Windows Backup to select a backup destination and backup content.

**Work completed:** Configured Advanced Sharing for a folder named `Profiles`, reviewed its share permissions and network discovery settings, opened Backup and Restore, selected the additional `Test Disk (E:)` volume as a backup destination, and explored the backup content selection options.

**Evidence:** Sharing configuration, permissions, sharing properties, network discovery, Backup and Restore, destination selection, backup folder browsing and content selection.

**Result:** The backup activity was completed successfully. The screenshots show the configuration and selection stages; some were captured before the final completion result appeared.

![Profiles folder sharing](screenshots/43-configuring-profiles-folder-sharing.png)
![Share permissions](screenshots/44-profiles-folder-share-permissions.png)
![Folder sharing properties](screenshots/45-verifying-folder-sharing.png)
![Network discovery](screenshots/46-enabling-network-discovery.png)
![Windows Backup](screenshots/47-opening-windows-backup.png)
![Backup destination](screenshots/48-selecting-backup-destination.png)
![Backup folder](screenshots/49-browsing-backup-folder.png)
![Backup content options](screenshots/50-choosing-backup-content.png)
![Selecting files and folders](screenshots/51-selecting-files-and-folders-for-backup.png)

### 12. Delete a user profile

**Objective:** Locate and remove a locally stored Windows user profile.

**Work completed:** Opened Advanced System Settings, accessed User Profiles, identified the `Student2` profile and reached the confirmation prompt to delete it.

**Evidence:** User Profile settings, profile selection and deletion confirmation.

**Result:** The `Student2` profile was successfully deleted. The screenshots show the steps leading up to deletion, including the confirmation prompt, and were captured before the final result appeared.

![User profile settings](screenshots/52-accessing-user-profile-settings.png)
![Student2 profile](screenshots/53-identifying-student2-profile.png)
![Deletion confirmation](screenshots/54-confirming-profile-deletion.png)

### 13. Restore a user profile from a backup

**Objective:** Use Windows Backup and Restore to locate backed-up files and restore selected data.

**Work completed:** Opened Backup and Restore, browsed the available backup, located the backed-up C: drive folder, selected the files for restoration, chose the original location and reviewed the successful restoration message.

**Evidence:** Backup and Restore, browsing backup files, selecting the backup folder and files, reviewing the restore selection, choosing the destination and successful restoration.

**Note:** The evidence confirms restoration of selected files. It does not independently prove that an entire Windows user profile, account settings or permissions were recreated.

![Backup and Restore](screenshots/55-windows-backup-and-restore.png)
![Browse backup files](screenshots/56-browse-backup-files.png)
![Select backup folder](screenshots/57-selecting-backup-folder.png)
![Select files for restoration](screenshots/58-selecting-files-for-restoration.png)
![Review restore selection](screenshots/59-reviewing-files-to-restore.png)
![Restore location](screenshots/60-choosing-restore-location.png)
![Successful file restoration](screenshots/61-files-restored-successfully.png)

### 14. Install Ubuntu Linux

**Objective:** Install Ubuntu Linux in a virtual machine, configure its network settings and test connectivity from the terminal.

**Work completed:** Selected English, continued without internet during setup, chose the interactive installation and default application selection, selected the erase-disk option for the virtual disk, reviewed the installation summary and installed Ubuntu 24.04 LTS. After installation, opened Network Settings and configured manual IPv4 settings: address `192.168.0.30`, prefix `24`, gateway `192.168.0.250`, and DNS `1.1.1.1`. Tested connectivity using `ping -c 4 cisco.com`; the captured output showed four packets transmitted, four received and 0% packet loss.

**Command used:**

```bash
ping -c 4 cisco.com
```

**Evidence:** Ubuntu language and network setup, installation choices, disk configuration, installation completion, login screen, network settings, manual IPv4 and DNS configuration, and successful ping test.

![Ubuntu language selection](screenshots/62-ubuntu-language-selection.png)
![Ubuntu network setup](screenshots/63-ubuntu-network-setup.png)
![Ubuntu installation choice](screenshots/64-ubuntu-installation-choice.png)
![Interactive installation](screenshots/65-ubuntu-interactive-installation.png)
![Ubuntu disk setup](screenshots/66-ubuntu-disk-setup.png)
![Ubuntu installation summary](screenshots/67-ubuntu-installation-summary.png)
![Ubuntu installation complete](screenshots/68-ubuntu-installation-complete.png)
![Ubuntu login](screenshots/69-ubuntu-login-screen.png)
![Ubuntu network settings](screenshots/70-ubuntu-network-settings.png)
![Manual IPv4 configuration](screenshots/71-ubuntu-manual-ip-configuration.png)
![IP address and gateway](screenshots/72-ubuntu-ip-address-and-gateway.png)
![DNS configuration](screenshots/73-ubuntu-dns-configuration.png)
![Ubuntu connectivity test](screenshots/74-ubuntu-connectivity-test.png)

## Skills practised

- Windows 11 installation and recovery
- Hyper-V virtual machine and virtual disk configuration
- Windows Disk Management, MBR and NTFS
- Windows file permissions and system-file protection
- Windows Security and device health checks
- PowerShell network configuration
- Device Manager and driver update checks
- Local user and profile management
- Folder sharing and access permissions
- Backup configuration and file restoration
- Ubuntu Linux installation and network configuration
- Basic network connectivity testing with `ping`

## Environment and safety

All destructive operations were performed as part of a guided training exercise in a virtual machine. The system-file deletion and virtual-disk erase operations were performed against the lab VM, not a personal or production computer. Configuration values shown are those captured in the training environment and should not be copied onto another network without checking for address conflicts and local network requirements.

## About this project

These activities were completed as part of practical CompTIA A+ study. The repository is intended to demonstrate hands-on learning, troubleshooting awareness, operating system familiarity and the ability to document technical work clearly.
