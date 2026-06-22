# nfs-shared
nfs-shared-directory-lab/

├── README.md
├── commands/
│   └── setup_commands.sh
├── notes/
│   └── troubleshooting.md
└── screenshots/
    └── nfs-directory-created.png


==================== README.md ====================

# NFS Shared Directory Lab

## Overview
This project demonstrates creating a user-specific shared directory on an NFS-mounted filesystem and applying proper ownership and permissions for secure access across multiple servers.

## Objective
Create a personal shared directory on an NFS mount that persists across systems and restrict access to the user only.

## Technologies Used
- Linux (RHEL/CentOS)
- NFS (Network File System)
- FreeIPA
- File Permissions & Ownership

## Setup Process

Verify NFS Mount:
df -h | grep nfs

Create Directory:
mkdir -p /nfs/incoming/home/fshelton

Set Ownership:
chown fshelton:fshelton /nfs/incoming/home/fshelton

Set Permissions:
chmod 700 /nfs/incoming/home/fshelton

## Verification

Check directory exists:
ls -ld /nfs/incoming/home/fshelton

Verify ownership:
ls -l /nfs/incoming/home

Verify permissions:
stat /nfs/incoming/home/fshelton

Test access:
cd /nfs/incoming/home/fshelton

## Outcome
Successfully created a secure shared directory on the NFS mount with correct ownership and restricted permissions, allowing the user to access personal files across multiple servers.

## Troubleshooting

- Directory not accessible  
- Incorrect permissions or ownership applied  

- NFS not mounted  
- Verified using:
  df -h  

- Permission denied errors  
- Fixed using:
  chown fshelton:fshelton /nfs/incoming/home/fshelton  
  chmod 700 /nfs/incoming/home/fshelton  

- Directory not persisting across servers  
- Confirmed NFS mount configuration in /etc/fstab  

## Author
Farrell L. Shelton


==================== commands/setup_commands.sh ====================

#!/bin/bash

# Verify NFS mount
df -h | grep nfs

# Create shared directory
mkdir -p /nfs/incoming/home/fshelton

# Set ownership
chown fshelton:fshelton /nfs/incoming/home/fshelton

# Set permissions
chmod 700 /nfs/incoming/home/fshelton

# Verify directory
ls -ld /nfs/incoming/home/fshelton

# Check detailed info
stat /nfs/incoming/home/fshelton


==================== notes/troubleshooting.md ====================

# Troubleshooting Notes

## Issue: Permission denied
Cause:
- Incorrect ownership or permissions

Fix:
- Set correct owner:
  chown fshelton:fshelton /nfs/incoming/home/fshelton
- Apply secure permissions:
  chmod 700 /nfs/incoming/home/fshelton

## Issue: Directory not accessible across servers
Cause:
- NFS not properly mounted

Fix:
- Verify mount:
  df -h
- Check /etc/fstab configuration
- Remount if needed:
  mount -a

## Issue: Directory not created
Cause:
- Incorrect path or missing parent directories

Fix:
- Use recursive creation:
  mkdir -p /nfs/incoming/home/fshelton

## Issue: Ownership not applied
Cause:
- User does not exist or typo in username

Fix:
- Verify user:
  id fshelton
- Reapply ownership:
  chown fshelton:fshelton /nfs/incoming/home/fshelton


==================== GIT COMMANDS ====================

git init
git add .
git commit -m "NFS Shared Directory Lab with permissions and ownership"
git branch -M main
git remote add origin <your-repo-link>
git push -u origin main
