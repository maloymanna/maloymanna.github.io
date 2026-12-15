---
author: maloymanna
comments: true
date: 2025-10-22
layout: post
slug: automate-keepass-sync-from-linux-to-cloud
title: "Automate KeePass sync from Linux to cloud"
layout: post
description: "Automate KeePass backup from Linux to Google Drive and OneDrive"
categories:
- linux, security
tags:
- linux, security, productivity
---
Neither Google nor Microsoft provide native Linux clients for their popular online storage systems: Google Drive and OneDrive. This is expected as Linux is not mainstream in the consumer space, even though it's huge in the server space on both Google Cloud Platform or Azure Cloud, as well as on Amazon Web Services.  
The Linux ecosystem though is not short of alternatives, and several unofficial clients are available on the internet/ Github to be used to setup synchronization and backup to these cloud drives.  
Examples of some alternatives Linux clients: 

- Google Drive: [KIO GDrive](https://community.kde.org/KIO_GDrive), [Drive](https://github.com/odeke-em/drive)  
- OneDrive:  [A client](https://github.com/abraunegg/onedrive), [A GUI](https://github.com/bpozdena/OneDriveGUI)  

**Why KeePass?**  
While the setup of these tools is straightforward, using unauthenticated github repositories comes with its own security risks e.g. malware or data exfiltration.
For discerning users, one particular interesting case is the backup of password files to cloud drives. Such users have already discounted options like:

| Option | Risk / Disadvantage |
|--------|:---------------------|
| Online password managers | Privacy and security aren't as reliable as Big Tech, hack stories abound e.g. [LastPass data breach](https://blog.lastpass.com/posts/notice-of-recent-security-incident) |
| Browser's in-built password manager | High possibility of leakage during multi-tasking, at risk from rogue extensions or malware e.g. RedLine Stealer |  

One of the safer options is to use a trusted offline password manager like [KeePass](https://keepass.info). That still leaves the problem of having access to it across your devices like mobiles and computers, with the latest updated passwords. And hence the required backup to cloud drives.

**Scripting the solution**
A simple solution to automate the sync involves just 2 steps:

1. Use [`rclone`](https://rclone.org/) to check file changes and sync to cloud drives
2. A simple bash script to tie it all together

**Step 1 - install the tools**
On a Ubuntu based distro, I used: 

```bash
sudo apt update
sudo apt install inotify-tools rclone -y
```

**Step 2 - configure rclone for Google Drive and OneDrive**
***Google Drive***

- Run `rclone config`
- Select `n` for new remote
- Give a name `googledrive`
- Select `drive` for Google Drive [Option 22 for rclone 1.71.2]
- Follow OAuth steps in browser to authenticate
- Select Advanced Options to scope rclone access with least privilege. e.g. to restrict rclone to a specific folder hierarchy, set the `root_folder_id`. So if the folder you want rclone to use has a URL which looks like `https://drive.google.com/drive/folders/1XyfxxxxxxxxxxxxxxxxxxxxxxxxxKHCh` in the browser, then you use `1XyfxxxxxxxxxxxxxxxxxxxxxxxxxKHCh` as the `root_folder_id` in the config.

***OneDrive***  
While testing I found the same process failed for OneDrive, when using rclone version < 1.62.
The process works differently for OneDrive because Microsoft uses different authentication scopes for read vs write operations. I also found that rclone doesn't have fine-grained scopes for OneDrive.

- Force a clean flow using `rclone authorize "onedrive"`
- This prints a message to check redirect URL is set correctly to `http://localhost:53682` and `Waiting for code...`
- The browser is opened to Microsoft login and consent page: `https://account.live.com/Consent/Update...`
- After allowing access, a JSON access token is printed out on the screen `{"access_token":..."expires_in":3599}`
- Copy and keep this token text
- Run `rclone config` as for Google Drive, but do not use auto config
- When prompted to paste the result of `rclone authorize "onedrive"`, paste the JSON access token from the previous step
- This would ensure the right scopes are applied for rclone to authenticate for the file sync (Step 3 script).

**Step 3 - Bash script to bring it altogether**

- See bash script below ([also linked](https://github.com/maloymanna/nixscripts/blob/main/sync-keepass.sh))

```bash
#!/bin/bash

# Configuration
LOCAL_FILE="$HOME/Documents/KeePass.kdbx"   # <-- KeePass path
GOOGLEDRIVE_REMOTE="googledrive:KeePass/"   # Folder in Google Drive
ONEDRIVE_REMOTE="onedrive:KeePass/"         # Folder in OneDrive

# Ensure destination folders exist (optional but safe)
rclone mkdir "$GOOGLEDRIVE_REMOTE"
rclone mkdir "$ONEDRIVE_REMOTE"

# Returns 0 (true) if local file differs from remote, 1 (false) if identical
remote_differs() {
    local remote="$1"
    local remote_path="${remote}$(basename "$LOCAL_FILE")"

    # If remote file doesn't exist, it needs syncing
    if ! rclone lsf "$remote_path" > /dev/null 2>&1; then
        return 0
    fi

    # Compare file sizes (works with all backends, no hash algorithm required)
    local local_size remote_size
    local_size=$(stat -c%s "$LOCAL_FILE" 2>/dev/null)
    remote_size=$(rclone lsl "$remote_path" 2>/dev/null | awk '{print $1}')

    # If we can't determine sizes, assume differs to be safe
    if [ -z "$local_size" ] || [ -z "$remote_size" ]; then
        return 0
    fi

    [ "$local_size" != "$remote_size" ]
}

# Function to sync file
sync_file() {
    local changed=0

    # Check Google Drive
    if remote_differs "$GDRIVE_REMOTE"; then
        changed=1
    fi

    # Check OneDrive
    if remote_differs "$ONEDRIVE_REMOTE"; then
        changed=1
    fi

    if [ "$changed" -eq 0 ]; then
        echo "$(date): File unchanged. Skipping sync."
        return 0
    fi

    echo "$(date): File changed. Syncing to cloud..."

    # Upload to Google Drive (only if it differs)
    if remote_differs "$GDRIVE_REMOTE"; then
        rclone copy "$LOCAL_FILE" "$GDRIVE_REMOTE" --progress
        if [ $? -eq 0 ]; then
            echo "$(date): ✅ Sync to Google Drive successful."
        else
            echo "$(date): ❌ Failed to sync to Google Drive."
        fi
    else
        echo "$(date): Google Drive already up to date."
    fi

    # Upload to OneDrive (only if it differs)
    if remote_differs "$ONEDRIVE_REMOTE"; then
        rclone copy "$LOCAL_FILE" "$ONEDRIVE_REMOTE" --progress
        if [ $? -eq 0 ]; then
            echo "$(date): ✅ Sync to OneDrive successful."
        else
            echo "$(date): ❌ Failed to sync to OneDrive."
        fi
    else
        echo "$(date): OneDrive already up to date."
    fi
}

# Compare files for changes
echo "Checking changes before remote sync for: $LOCAL_FILE"
sync_file
echo "Exiting."
```

- Make the script executable `chmod +x ~/sync-keepass.sh`
- Add the script to `~/.bashrc` or `~/.profile` and/or add to Autostart/ systemd user service. 
