# 🐧 Linux File System Hierarchy
Linux uses a **hierarchical (tree-like) file system**, where everything starts from the root directory `/`.
---
## 🌳 Root Directory
`/` → The top-level directory in Linux  
All files and directories originate from here.
---
## 📂 Important Directories
- **/home** → Stores user files and personal data  
- **/root** → Home directory of the root (admin) user  
- **/etc** → System configuration files  
- **/var** → Logs and frequently changing data  
- **/usr** → Installed applications and user programs  
- **/bin** → Basic system commands (e.g., ls, cp, mv)  
- **/sbin** → System administration commands  
- **/tmp** → Temporary files (auto-deleted later)  
- **/dev** → Device files (hardware representation)  
- **/proc** → System and process information (virtual files)

## 📂 Additional Important Directories

### /lib
- System libraries required by /bin and /sbin
---
### /boot
- Boot loader files (kernel, GRUB)
- Required to start system
---
### /sys
- System hardware and kernel info
---
### /run
- Runtime system data (process info)
---
### /mnt
- Temporary mount point (manual mounts)
---
### /media
- Auto-mounted devices (USB, CD)
---
### /opt
- Optional software / third-party apps
---
### /srv
- Service data (web, FTP servers)

