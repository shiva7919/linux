# linux
cheat-sheet

# 🐧 Linux Commands Cheat Sheet

## 1. Getting Help & Info
| Command | Description |
|--------|-------------|
| `man <command>` | Shows the manual page |
| `--help` | Command help |
| `whatis <cmd>` | Short command description |
| `which <cmd>` | Shows path of command |
| `type <cmd>` | Tells if command is built-in or external |
| `info <cmd>` | Detailed command info |

---

## 2. File & Directory Operations
| Command | Description |
|--------|-------------|
| `ls`, `ls -l`, `ls -a` | List files, long list, all files |
| `cd <dir>` | Change directory |
| `pwd` | Print working directory |
| `mkdir <dir>` | Create new directory |
| `rmdir <dir>` | Remove empty directory |
| `rm <file>`, `rm -r`, `rm -rf` | Remove files/directories |
| `cp <src> <dest>`, `cp -r` | Copy file/directory |
| `mv <src> <dest>` | Move or rename |
| `ln -s <target> <link>` | Create symbolic link |
| `touch <file>` | Create empty file |
| `cat`, `more`, `less` | View file contents |
| `head`, `tail` | Show start/end of files |

---

## 3. Permissions & Ownership
| Command | Description |
|--------|-------------|
| `chmod 755 file` | Change permissions |
| `chown user file` | Change file owner |
| `chown user:group file` | Change owner & group |
| `chgrp group file` | Change group ownership |
| `umask` | Set default permissions |

---

## 4. Compression & Archiving
| Command | Description |
|--------|-------------|
| `tar -cf`, `-xf` | Create/extract tar |
| `tar -czf`, `-xzf` | Gzip tarball |
| `gzip`, `gzip -d` | Compress/decompress |
| `zip`, `unzip` | ZIP files |

---

## 5. Process / Job Control
| Command | Description |
|--------|-------------|
| `ps`, `ps aux` | Show processes |
| `top`, `htop` | Real-time processes |
| `kill <PID>`, `kill -9` | Terminate process |
| `pkill <name>`, `pgrep` | By name |
| `jobs`, `fg`, `bg` | Manage jobs |
| `&`, `nohup cmd &` | Background processes |

---

## 6. System Information
| Command | Description |
|--------|-------------|
| `uname -a`, `-r` | Kernel info |
| `hostname`, `hostname -I` | Hostname & IP |
| `uptime`, `whoami`, `id` | User/system info |
| `dmesg` | Boot messages |
| `lscpu`, `lsblk`, `lspci`, `lsusb` | Hardware info |
| `free -h`, `df -h`, `du -sh` | Memory/disk usage |

---

## 7. Networking & Remote
| Command | Description |
|--------|-------------|
| `ip addr`, `ifconfig` | Show IPs/interfaces |
| `ping <host>` | Ping host |
| `netstat -tuln`, `ss -tuln` | Network ports |
| `ssh user@host` | SSH login |
| `scp file user@host:/path` | Secure copy |
| `rsync -a src dest` | Sync files |
| `curl <URL>`, `wget <URL>` | Download files |

---

## 8. Disk & Filesystem
| Command | Description |
|--------|-------------|
| `fdisk -l` | List partitions |
| `mkfs.ext4 /dev/sdX1` | Create FS |
| `mount /dev/sdX1 /mnt` | Mount disk |
| `umount /mnt` | Unmount |
| `fsck /dev/sdX` | Check FS |
| `df -h`, `du -sh` | Disk usage |

---

## 9. Search, Filter & Text Processing
| Command | Description |
|--------|-------------|
| `grep <pat> file`, `-r` | Search text |
| `sed`, `awk` | Stream editing |
| `cut`, `sort`, `uniq` | Text tools |
| `wc -l`, `-w` | Count lines/words |
| `diff file1 file2` | Compare files |
| `find /path -name "*.log"` | Find files |
| `locate <file>`, `updatedb` | Fast file search |

---

## 10. Users & Groups
| Command | Description |
|--------|-------------|
| `useradd`, `adduser` | Add user |
| `userdel <user>` | Delete user |
| `usermod -aG group user` | Add to group |
| `groupadd`, `passwd` | Group/pass |
| `su - user`, `sudo` | Switch/run as root |

---

## 11. Shell & Environment
| Command | Description |
|--------|-------------|
| `echo $VAR`, `export VAR=value` | Environment variables |
| `alias name='cmd'` | Create alias |
| `history`, `!!`, `!n`, `!prefix` | History tricks |
| `ctrl + C`, `ctrl + Z` | Kill/suspend command |
| `fg`, `bg` | Foreground/background |
| `sleep N`, `&&`, `||` | Command chaining |

---

## 12. Package Management

### Debian/Ubuntu (APT)
| Command | Description |
|--------|-------------|
| `sudo apt update`, `upgrade` | Update system |
| `sudo apt install <pkg>` | Install pkg |
| `apt search <pkg>` | Search |
| `dpkg -i <pkg.deb>` | Install .deb |

### RHEL/Fedora/CentOS (YUM/DNF)
| Command | Description |
|--------|-------------|
| `sudo yum install <pkg>` | Install pkg |
| `sudo dnf update` | Update |
| `rpm -ivh <pkg.rpm>` | Install RPM |

---

## 13. Shortcuts & Tips

- `Tab` — Auto-complete  
- `Ctrl + R` — Reverse history search  
- `Ctrl + A / E` — Start / end of line  
- `Ctrl + U / K / W` — Delete line/word  
- `!!`, `!prefix` — Run previous commands  
