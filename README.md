# Homelab Storage Setup  
Ubuntu Server + NTFS USB HDD + Samba + Tailscale

This document records the final, working configuration of a home lab storage setup using an external NTFS-formatted USB hard drive shared over the network using Samba, with secure remote access via Tailscale and documented iOS limitations.

This is a technical record, not a beginner tutorial.

---

## Overview

Components:
- Ubuntu Server
- External USB HDD (NTFS)
- Samba (SMB) for Windows clients
- Tailscale for secure remote access
- iOS access considerations

Goals:
- Multi-user read/write access on Windows
- Persistent storage across reboots
- Secure LAN + remote access
- Clear documentation of iOS limitations

---

## Disk Layout

- External USB HDD (4TB)
- Filesystem: NTFS
- Active partition: /dev/sdb2
- Mount point: /mnt/storage

Partition layout:

    sdb
    ├─sdb1   128M   (system/utility partition – unused)
    └─sdb2   3.6T   NTFS (data partition)

---

## NTFS Mount Configuration

Install NTFS support:

    sudo apt update
    sudo apt install ntfs-3g -y

Create mount point:

    sudo mkdir -p /mnt/storage

Persistent mount (/etc/fstab):

    UUID=<NTFS-UUID>  /mnt/storage  ntfs-3g  rw,uid=1000,gid=1000,umask=000,nofail  0  0

Mount and verify:

    sudo mount -a
    ls -ld /mnt/storage

Expected output:

    drwxrwxr-x user user /mnt/storage

---

## User Setup

Linux users:

    sudo adduser user1
    sudo adduser user2

Samba passwords:

    sudo smbpasswd -a user1
    sudo smbpasswd -a user2

---

## Samba Installation

    sudo apt install samba -y

---

## Samba Configuration

File: /etc/samba/smb.conf

Global settings (NAS-style, Windows-safe):

    [global]
       workgroup = WORKGROUP
       server role = standalone server
       obey pam restrictions = yes

       unix extensions = no
       ea support = yes
       store dos attributes = yes
       kernel oplocks = no
       map archive = no
       map hidden = no
       map system = no

Main share:

    [Storage]
       path = /mnt/storage
       browseable = yes
       read only = no
       writable = yes

       valid users = user1, user2
       force user = user
       force group = user

       create mask = 0666
       directory mask = 0777

Restart and validate:

    sudo systemctl restart smbd
    sudo testparm

---

## Windows Access

Clear cached SMB sessions (required after config changes):

    net use * /delete /y

(Reboot Windows once.)

Access path:

    \\<server-ip>\Storage

Result:
- Full read/write access
- Can be mapped as a network drive
- Works over LAN and Tailscale

---

## iOS Behavior (Important)

Observed behavior:
- Authentication succeeds
- SMB protocol: SMB3
- Encryption enabled
- User mapped correctly
- Files.app mounts the share as read-only

Verification on server:

    sudo smbstatus

Example output:

    Username: user1
    Protocol: SMB3_11
    Encryption: enabled

---

## Root Cause (Confirmed)

iOS Files.app does not support write access to SMB shares backed by NTFS on Linux.

This is a limitation of:
- iOS Files.app SMB client

This is NOT caused by:
- Samba misconfiguration
- NTFS permissions
- Authentication issues
- SMB protocol version
- UNIX extensions
- Bind mounts

No Samba-side configuration fully resolves this behavior.

---

## iOS Workarounds (Recommended)

Option 1 (Best):
- Use a third-party iOS file manager with SMB support
  - FE File Explorer
  - FileBrowser
  - Documents by Readdle
- Full read/write access

Option 2:
- Use SFTP instead of SMB for iOS access

---

## Bind Mount Experiment (Removed)

A bind mount exposing a subdirectory for iOS clients was tested.

Result:
- No improvement in iOS Files.app behavior
- Added complexity without benefit

Decision:
- Bind mount removed
- Configuration simplified

---

## Security Notes

- Samba uses authenticated users only (no guest access)
- Samba is not exposed directly to the internet
- Remote access is handled exclusively via Tailscale
- NTFS is used only for file storage (no databases or VM disks)

---

## Final State Summary

    NTFS mount:                Read/Write
    Windows SMB:               Full Read/Write
    iOS Files.app SMB:         Read-only (platform limitation)
    iOS third-party apps:      Full Read/Write
    Tailscale access:          Secure
    System stability:          Production-ready

---

## Future Improvements

- Migrate NTFS → ext4 if native iOS Files.app write access is required
- Add Nextcloud for cloud-style access
- Automate backups
- Split public and private SMB shares

---

This configuration is stable, intentional, and behaves as expected.
