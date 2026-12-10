---
tags: [linux, ubuntu, lpic, cheatsheet]
aliases: [Linux Commands, LPIC Cheat Sheet]
---

# Linux & LPIC command cheat sheet

**364 command entries · 26 categories · Ubuntu + distribution-independent administration**

> [!info] Scope
> Practical LPIC-1 and LPIC-2 reference, not every executable or every exam objective. Some tools require extra packages or another distribution. Examples use placeholders such as PID, user, host and /dev/sdX. Replace them before use.

> [!warning] Safety
> Practice privileged, destructive, disk, boot, firewall and account changes only in a disposable VM with snapshots. Do not execute every example blindly.

## Contents

- [[#01. Shell fundamentals|Shell fundamentals]]
- [[#02. File and directory management|File and directory management]]
- [[#03. File searching|File searching]]
- [[#04. Text processing|Text processing]]
- [[#05. Archives and backups|Archives and backups]]
- [[#06. Permissions and integrity|Permissions and integrity]]
- [[#07. Processes and resources|Processes and resources]]
- [[#08. Hardware and kernel|Hardware and kernel]]
- [[#09. Boot and services|Boot and services]]
- [[#10. Package management Debian and Ubuntu|Package management Debian and Ubuntu]]
- [[#11. Package management RPM distributions|Package management RPM distributions]]
- [[#12. Shared libraries|Shared libraries]]
- [[#13. Storage and filesystems|Storage and filesystems]]
- [[#14. Advanced storage LPIC-2|Advanced storage LPIC-2]]
- [[#15. Users and groups|Users and groups]]
- [[#16. Shell scripting and environment|Shell scripting and environment]]
- [[#17. Text editors|Text editors]]
- [[#18. Scheduling|Scheduling]]
- [[#19. Networking|Networking]]
- [[#20. DNS and web|DNS and web]]
- [[#21. Logging and time|Logging and time]]
- [[#22. Security and remote access|Security and remote access]]
- [[#23. Printing and mail|Printing and mail]]
- [[#24. Graphical environments|Graphical environments]]
- [[#25. LPIC-2 network services|LPIC-2 network services]]
- [[#26. Build tools and advanced administration|Build tools and advanced administration]]
- [[#Shell operators and regular expressions]]
- [[#Frequently used options and combinations]]
- [[#Configuration files]]
- [[#Discover commands on your own system]]

## 01. Shell fundamentals

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `pwd` | Print working directory | `pwd -P` |
> | `cd` | Change directory | `cd /etc; cd -; cd ~` |
> | `ls` | List files | `ls -lah` |
> | `printf` | Formatted output | `printf '%s\n' hello` |
> | `echo` | Print text | `echo "$HOME"` |
> | `type` | Identify command type | `type -a ls` |
> | `which` | Find executable in PATH | `which bash` |
> | `whereis` | Locate binary and manuals | `whereis bash` |
> | `command` | Resolve or invoke command | `command -v bash` |
> | `compgen` | Discover Bash commands | `compgen -c` |
> | `man` | Read manual | `man 5 passwd` |
> | `info` | Read GNU documentation | `info coreutils` |
> | `help` | Bash builtin help | `help cd` |
> | `apropos` | Search manual descriptions | `apropos network` |
> | `whatis` | Short manual description | `whatis ls` |
> | `history` | Command history | `history 20` |
> | `alias` | Define shortcut | `alias ll='ls -lah'` |
> | `unalias` | Remove shortcut | `unalias ll` |
> | `clear` | Clear terminal | `clear` |
> | `reset` | Reset terminal | `reset` |

[[#Contents|↑ Contents]]

## 02. File and directory management

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `mkdir` | Create directories | `mkdir -p lab/a/b` |
> | `rmdir` | Remove empty directory | `rmdir lab/a/b` |
> | `touch` | Create file or update timestamps | `touch notes.txt` |
> | `cp` | Copy files | `cp -av source destination` |
> | `mv` | Move or rename | `mv -i old new` |
> | `rm` | Remove files | `rm -i notes.txt` |
> | `file` | Identify file type | `file /bin/bash` |
> | `stat` | Show metadata | `stat notes.txt` |
> | `tree` | Display directory tree | `tree -a -L 2` |
> | `basename` | Extract filename | `basename /etc/passwd` |
> | `dirname` | Extract parent path | `dirname /etc/passwd` |
> | `realpath` | Resolve absolute path | `realpath .` |
> | `readlink` | Read symbolic link | `readlink -f /bin` |
> | `ln` | Create hard or symbolic link | `ln -s target link` |
> | `install` | Copy and set permissions | `install -m 755 script.sh ~/bin/script` |
> | `mktemp` | Create temporary file | `mktemp` |

[[#Contents|↑ Contents]]

## 03. File searching

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `find` | Search filesystem | `find ~ -type f -name '*.txt'` |
> | `locate` | Search filename database | `locate passwd` |
> | `updatedb` | Refresh locate database | `sudo updatedb` |

[[#Contents|↑ Contents]]

## 04. Text processing

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `cat` | Concatenate files | `cat /etc/os-release` |
> | `tac` | Reverse line order | `tac notes.txt` |
> | `less` | Page through text | `less /etc/services` |
> | `more` | Page through text | `more notes.txt` |
> | `head` | First lines | `head -n 10 notes.txt` |
> | `tail` | Last lines or follow | `tail -f app.log` |
> | `cut` | Extract fields | `cut -d: -f1 /etc/passwd` |
> | `paste` | Merge lines | `paste a.txt b.txt` |
> | `sort` | Sort lines | `sort -nr numbers.txt` |
> | `uniq` | Collapse adjacent duplicates | `uniq -c sorted.txt` |
> | `wc` | Count lines words bytes | `wc -l /etc/passwd` |
> | `tr` | Translate characters | `tr 'a-z' 'A-Z' < notes.txt` |
> | `nl` | Number lines | `nl notes.txt` |
> | `od` | Dump binary data | `od -Ax -tx1 notes.txt` |
> | `hexdump` | Hexadecimal display | `hexdump -C notes.txt` |
> | `split` | Split file | `split -l 100 notes.txt part-` |
> | `join` | Join sorted files by field | `join a.txt b.txt` |
> | `comm` | Compare sorted files | `comm -12 a.txt b.txt` |
> | `diff` | Compare files | `diff -u old.txt new.txt` |
> | `cmp` | Compare bytes | `cmp a.txt b.txt` |
> | `patch` | Apply diff | `patch -p1 < change.patch` |
> | `sed` | Stream editing | `sed 's/old/new/g' notes.txt` |
> | `awk` | Field processing | `awk -F: '{print $1}' /etc/passwd` |
> | `grep` | Search text | `grep -Ein 'error\|warning' app.log` |
> | `tee` | Copy input to file and stdout | `tee output.txt` |
> | `xargs` | Build arguments from input | `find . -name '*.txt' -print0 \| xargs -0 wc -l` |
> | `fmt` | Reformat paragraphs | `fmt -w 72 notes.txt` |
> | `pr` | Format for printing | `pr notes.txt` |
> | `expand` | Convert tabs to spaces | `expand -t 4 notes.txt` |
> | `unexpand` | Convert spaces to tabs | `unexpand -a notes.txt` |
> | `strings` | Extract printable strings | `strings /bin/ls` |

[[#Contents|↑ Contents]]

## 05. Archives and backups

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `tar` | Archive files | `tar -czf backup.tar.gz lab/` |
> | `cpio` | Archive from file list | `find lab -print \| cpio -o > lab.cpio` |
> | `dd` | Copy raw data blocks | `dd if=/dev/zero of=test.img bs=1M count=10` |
> | `gzip` | Compress | `gzip -k notes.txt` |
> | `gunzip` | Decompress | `gunzip notes.txt.gz` |
> | `bzip2` | Compress | `bzip2 -k notes.txt` |
> | `bunzip2` | Decompress | `bunzip2 notes.txt.bz2` |
> | `xz` | Compress | `xz -k notes.txt` |
> | `unxz` | Decompress | `unxz notes.txt.xz` |
> | `zcat` | Read gzip data | `zcat notes.txt.gz` |
> | `bzcat` | Read bzip2 data | `bzcat notes.txt.bz2` |
> | `xzcat` | Read xz data | `xzcat notes.txt.xz` |
> | `zip` | Create ZIP | `zip -r lab.zip lab/` |
> | `unzip` | Extract ZIP | `unzip -l lab.zip` |
> | `rsync` | Synchronize files | `rsync -av --dry-run lab/ backup/` |

[[#Contents|↑ Contents]]

## 06. Permissions and integrity

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `chmod` | Change mode | `chmod 640 notes.txt` |
> | `chown` | Change owner | `sudo chown user:group notes.txt` |
> | `chgrp` | Change group | `chgrp group notes.txt` |
> | `umask` | Default permission mask | `umask 027` |
> | `getfacl` | Read ACL | `getfacl notes.txt` |
> | `setfacl` | Set ACL | `setfacl -m u:user:r notes.txt` |
> | `chattr` | Change filesystem attributes | `sudo chattr +i notes.txt` |
> | `lsattr` | List attributes | `lsattr notes.txt` |
> | `md5sum` | MD5 checksum | `md5sum notes.txt` |
> | `sha256sum` | SHA-256 checksum | `sha256sum notes.txt` |
> | `sha512sum` | SHA-512 checksum | `sha512sum notes.txt` |

[[#Contents|↑ Contents]]

## 07. Processes and resources

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `ps` | Process snapshot | `ps aux` |
> | `top` | Interactive process monitor | `top` |
> | `htop` | Enhanced process monitor | `htop` |
> | `pgrep` | Find process IDs | `pgrep -a bash` |
> | `pkill` | Signal matching processes | `pkill -TERM -x sleep` |
> | `kill` | Signal PID | `kill -TERM PID` |
> | `killall` | Signal by process name | `killall -TERM sleep` |
> | `jobs` | List shell jobs | `jobs -l` |
> | `bg` | Resume job in background | `bg %1` |
> | `fg` | Bring job foreground | `fg %1` |
> | `nohup` | Ignore hangup | `nohup sleep 300 &` |
> | `nice` | Start with priority adjustment | `nice -n 10 sleep 60` |
> | `renice` | Adjust priority | `renice 10 -p PID` |
> | `watch` | Repeat command | `watch -n 2 free -h` |
> | `sleep` | Wait | `sleep 5` |
> | `free` | Memory usage | `free -h` |
> | `uptime` | Uptime and load | `uptime` |
> | `vmstat` | System statistics | `vmstat 1 5` |
> | `iostat` | Disk and CPU statistics | `iostat -xz 1` |
> | `sar` | Historical activity | `sar -u 1 5` |
> | `pidstat` | Per-process statistics | `pidstat 1 5` |
> | `pstree` | Process hierarchy | `pstree -p` |
> | `lsof` | Open files | `lsof -i` |
> | `fuser` | Processes using file | `fuser -v /tmp` |
> | `screen` | Terminal multiplexer | `screen -S lab` |
> | `tmux` | Terminal multiplexer | `tmux new -s lab` |
> | `time` | Measure runtime | `time ls` |
> | `ulimit` | Shell resource limits | `ulimit -a` |

[[#Contents|↑ Contents]]

## 08. Hardware and kernel

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `uname` | Kernel information | `uname -a` |
> | `lscpu` | CPU details | `lscpu` |
> | `lsusb` | USB devices | `lsusb` |
> | `lspci` | PCI devices | `lspci -k` |
> | `lshw` | Hardware inventory | `sudo lshw -short` |
> | `lsmod` | Loaded modules | `lsmod` |
> | `modinfo` | Module metadata | `modinfo loop` |
> | `modprobe` | Load or remove module | `sudo modprobe loop` |
> | `insmod` | Insert module file | `sudo insmod module.ko` |
> | `rmmod` | Remove module | `sudo rmmod module_name` |
> | `dmesg` | Kernel messages | `sudo dmesg -T` |
> | `sysctl` | Kernel parameters | `sysctl -a` |
> | `udevadm` | Device manager information | `udevadm info --query=all --name=/dev/null` |
> | `dmidecode` | Firmware hardware data | `sudo dmidecode -t system` |

[[#Contents|↑ Contents]]

## 09. Boot and services

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `systemctl` | Manage systemd units | `systemctl list-units --type=service` |
> | `journalctl` | Read systemd journal | `journalctl -b -p warning` |
> | `shutdown` | Schedule shutdown | `shutdown -k +10` |
> | `reboot` | Restart system | `sudo reboot` |
> | `poweroff` | Power off | `sudo poweroff` |
> | `init` | Change runlevel | `init 3` |
> | `telinit` | Change SysV runlevel | `telinit 3` |
> | `runlevel` | Show runlevel | `runlevel` |
> | `wall` | Broadcast message | `wall 'Maintenance notice'` |
> | `grub-install` | Install bootloader | `grub-install --help` |
> | `grub-mkconfig` | Generate GRUB config | `grub-mkconfig --help` |
> | `update-grub` | Regenerate Ubuntu GRUB config | `sudo update-grub` |
> | `update-initramfs` | Manage Ubuntu initramfs | `update-initramfs -h` |
> | `systemd-analyze` | Analyze boot | `systemd-analyze blame` |
> | `service` | Manage legacy service interface | `service --status-all` |

[[#Contents|↑ Contents]]

## 10. Package management Debian and Ubuntu

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `apt` | Manage packages | `apt list --installed` |
> | `apt-get` | Scriptable package management | `sudo apt-get update` |
> | `apt-cache` | Query package metadata | `apt-cache policy bash` |
> | `apt-file` | Find package containing file | `apt-file search bin/ls` |
> | `dpkg` | Manage local DEB packages | `dpkg -L bash` |
> | `dpkg-query` | Query installed packages | `dpkg-query -W bash` |
> | `dpkg-reconfigure` | Reconfigure package | `sudo dpkg-reconfigure tzdata` |
> | `apt-mark` | Manage package marks | `apt-mark showmanual` |
> | `snap` | Manage snaps | `snap list` |

[[#Contents|↑ Contents]]

## 11. Package management RPM distributions

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `rpm` | Manage RPM packages | `rpm -qa` |
> | `rpm2cpio` | Convert RPM archive | `rpm2cpio package.rpm > package.cpio` |
> | `yum` | Manage RPM repositories | `yum repolist` |
> | `dnf` | Manage RPM packages | `dnf info bash` |
> | `zypper` | SUSE package manager | `zypper search bash` |

[[#Contents|↑ Contents]]

## 12. Shared libraries

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `ldd` | List dynamic dependencies | `ldd /bin/ls` |
> | `ldconfig` | Manage library cache | `ldconfig -p` |
> | `readelf` | Inspect ELF binary | `readelf -d /bin/ls` |

[[#Contents|↑ Contents]]

## 13. Storage and filesystems

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `lsblk` | List block devices | `lsblk -f` |
> | `blkid` | Show filesystem identifiers | `sudo blkid` |
> | `fdisk` | Partition disks | `sudo fdisk -l` |
> | `gdisk` | GPT partition tool | `sudo gdisk -l /dev/sdX` |
> | `parted` | Partition disks | `sudo parted -l` |
> | `mkfs` | Create filesystem | `mkfs --help` |
> | `mke2fs` | Create ext filesystem | `mke2fs -n test.img` |
> | `mkfs.ext4` | Create ext4 filesystem | `mkfs.ext4 --help` |
> | `mkswap` | Initialize swap | `mkswap --help` |
> | `swapon` | Enable or list swap | `swapon --show` |
> | `swapoff` | Disable swap | `swapoff --help` |
> | `df` | Filesystem free space | `df -hT` |
> | `du` | Directory usage | `du -sh ~` |
> | `mount` | Mount filesystem | `mount \| head` |
> | `umount` | Unmount filesystem | `umount --help` |
> | `findmnt` | Inspect mounts | `findmnt` |
> | `fsck` | Check filesystem | `fsck -N /dev/sdX` |
> | `e2fsck` | Check ext filesystem | `e2fsck -n test.img` |
> | `tune2fs` | Inspect or tune ext filesystem | `tune2fs -l test.img` |
> | `dumpe2fs` | Ext filesystem metadata | `dumpe2fs -h test.img` |
> | `xfs_repair` | Repair XFS | `xfs_repair -n /dev/sdX` |
> | `xfs_info` | Inspect XFS | `xfs_info /mountpoint` |
> | `xfs_fsr` | Defragment XFS | `xfs_fsr --help` |
> | `xfs_db` | Inspect XFS internals | `xfs_db -r /dev/sdX` |
> | `btrfs` | Manage Btrfs | `btrfs filesystem show` |
> | `lsblk` | Show disk topology | `lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS` |
> | `losetup` | Manage loop devices | `losetup -a` |
> | `sync` | Flush buffered writes | `sync` |

[[#Contents|↑ Contents]]

## 14. Advanced storage LPIC-2

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `pvs` | List LVM physical volumes | `sudo pvs` |
> | `vgs` | List volume groups | `sudo vgs` |
> | `lvs` | List logical volumes | `sudo lvs` |
> | `pvcreate` | Initialize LVM physical volume | `pvcreate --help` |
> | `vgcreate` | Create volume group | `vgcreate --help` |
> | `lvcreate` | Create logical volume | `lvcreate --help` |
> | `lvextend` | Extend logical volume | `lvextend --help` |
> | `lvreduce` | Reduce logical volume | `lvreduce --help` |
> | `vgextend` | Extend volume group | `vgextend --help` |
> | `resize2fs` | Resize ext filesystem | `resize2fs -P /dev/sdX` |
> | `xfs_growfs` | Grow XFS | `xfs_growfs -n /mountpoint` |
> | `mdadm` | Manage software RAID | `sudo mdadm --detail --scan` |
> | `cryptsetup` | Manage encrypted disks | `cryptsetup --help` |
> | `smartctl` | Disk health | `sudo smartctl -a /dev/sdX` |
> | `hdparm` | Disk parameters | `sudo hdparm -I /dev/sdX` |

[[#Contents|↑ Contents]]

## 15. Users and groups

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `whoami` | Current effective user | `whoami` |
> | `id` | User and group IDs | `id` |
> | `who` | Logged-in users | `who` |
> | `w` | User activity | `w` |
> | `last` | Login history | `last -n 10` |
> | `lastlog` | Last login per user | `lastlog` |
> | `groups` | Group membership | `groups` |
> | `useradd` | Create user | `sudo useradd -m labuser` |
> | `adduser` | Ubuntu interactive user creation | `sudo adduser labuser` |
> | `userdel` | Delete user | `sudo userdel labuser` |
> | `usermod` | Modify user | `sudo usermod -aG labgroup labuser` |
> | `groupadd` | Create group | `sudo groupadd labgroup` |
> | `groupdel` | Delete group | `sudo groupdel labgroup` |
> | `groupmod` | Modify group | `sudo groupmod -n newgroup labgroup` |
> | `passwd` | Change password | `passwd` |
> | `chage` | Password aging | `sudo chage -l labuser` |
> | `getent` | Query name service database | `getent passwd` |
> | `newgrp` | Change active group | `newgrp labgroup` |
> | `vipw` | Safely edit passwd | `sudo vipw` |
> | `vigr` | Safely edit group | `sudo vigr` |

[[#Contents|↑ Contents]]

## 16. Shell scripting and environment

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `bash` | Run Bash | `bash script.sh` |
> | `sh` | Run POSIX shell | `sh script.sh` |
> | `env` | Show or set environment | `env` |
> | `printenv` | Print environment variable | `printenv PATH` |
> | `export` | Export variable | `export EDITOR=vim` |
> | `set` | Shell options and parameters | `set -o` |
> | `unset` | Remove variable | `unset EDITOR` |
> | `source` | Execute in current shell | `source ~/.bashrc` |
> | `read` | Read input | `read -r name` |
> | `test` | Evaluate condition | `test -f notes.txt` |
> | `shift` | Shift positional arguments | `shift` |
> | `exit` | Exit shell | `exit 0` |
> | `exec` | Replace shell process | `exec bash` |
> | `trap` | Handle signals | `trap 'echo done' EXIT` |
> | `getopts` | Parse script options | `getopts ab: opt` |
> | `true` | Return success | `true` |
> | `false` | Return failure | `false` |
> | `seq` | Generate numbers | `seq 1 10` |
> | `expr` | Evaluate expression | `expr 2 + 3` |

[[#Contents|↑ Contents]]

## 17. Text editors

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `vi` | Edit text | `vi notes.txt` |
> | `vim` | Enhanced vi | `vim notes.txt` |
> | `nano` | Simple editor | `nano notes.txt` |
> | `emacs` | Extensible editor | `emacs notes.txt` |

[[#Contents|↑ Contents]]

## 18. Scheduling

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `crontab` | Manage user cron jobs | `crontab -l` |
> | `cron` | Cron daemon | `systemctl status cron` |
> | `at` | Schedule one-time task | `at 15:00` |
> | `atq` | List scheduled tasks | `atq` |
> | `atrm` | Remove scheduled task | `atrm 1` |
> | `batch` | Schedule when load permits | `batch` |

[[#Contents|↑ Contents]]

## 19. Networking

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `ip` | Interfaces routes neighbors | `ip -br addr` |
> | `ss` | Socket statistics | `ss -tuln` |
> | `ping` | Test reachability | `ping -c 4 127.0.0.1` |
> | `ping6` | IPv6 reachability | `ping6 -c 4 ::1` |
> | `traceroute` | Trace route | `traceroute example.org` |
> | `tracepath` | Trace path and MTU | `tracepath example.org` |
> | `hostname` | Show hostname | `hostname` |
> | `hostnamectl` | Manage hostname | `hostnamectl status` |
> | `nmcli` | NetworkManager CLI | `nmcli device status` |
> | `ifconfig` | Legacy interfaces | `ifconfig -a` |
> | `netstat` | Legacy socket statistics | `netstat -tuln` |
> | `route` | Legacy routing table | `route -n` |
> | `ifup` | Bring interface up | `ifup --help` |
> | `ifdown` | Bring interface down | `ifdown --help` |
> | `nc` | TCP/UDP utility | `nc -vz localhost 22` |
> | `ethtool` | Ethernet settings | `ethtool eth0` |
> | `tcpdump` | Capture packets | `sudo tcpdump -i any -c 10` |
> | `mtr` | Route diagnostics | `mtr -r -c 5 example.org` |

[[#Contents|↑ Contents]]

## 20. DNS and web

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `dig` | DNS query | `dig example.org A` |
> | `host` | DNS lookup | `host example.org` |
> | `nslookup` | DNS lookup | `nslookup example.org` |
> | `resolvectl` | Systemd DNS status | `resolvectl status` |
> | `curl` | Transfer data | `curl -I https://example.org` |
> | `wget` | Download file | `wget https://example.org/` |

[[#Contents|↑ Contents]]

## 21. Logging and time

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `logger` | Write system log | `logger 'LPIC lab test'` |
> | `logrotate` | Rotate logs | `logrotate -d /etc/logrotate.conf` |
> | `date` | Show or format date | `date '+%F %T'` |
> | `timedatectl` | Time settings | `timedatectl status` |
> | `hwclock` | Hardware clock | `sudo hwclock --show` |
> | `locale` | Locale settings | `locale` |
> | `localectl` | System locale | `localectl status` |
> | `tzselect` | Select timezone | `tzselect` |
> | `ntpq` | NTP status | `ntpq -p` |
> | `chronyc` | Chrony status | `chronyc tracking` |

[[#Contents|↑ Contents]]

## 22. Security and remote access

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `sudo` | Run with delegated privileges | `sudo -l` |
> | `su` | Switch user | `su - labuser` |
> | `visudo` | Safely edit sudoers | `sudo visudo -c` |
> | `ssh` | Remote shell | `ssh user@host` |
> | `scp` | Copy over SSH | `scp notes.txt user@host:/tmp/` |
> | `sftp` | Secure file transfer | `sftp user@host` |
> | `ssh-keygen` | Generate SSH keys | `ssh-keygen -t ed25519` |
> | `ssh-agent` | SSH key agent | `eval "$(ssh-agent -s)"` |
> | `ssh-add` | Load SSH key | `ssh-add ~/.ssh/id_ed25519` |
> | `ssh-copy-id` | Install public key | `ssh-copy-id user@host` |
> | `gpg` | Encrypt and sign | `gpg --list-keys` |
> | `gpg-agent` | Manage GPG agent | `gpg-agent --version` |
> | `openssl` | TLS and crypto tools | `openssl version` |
> | `nmap` | Inspect authorized network hosts | `nmap -sT localhost` |
> | `ufw` | Ubuntu firewall | `sudo ufw status verbose` |
> | `iptables` | Legacy firewall rules | `sudo iptables -L -n` |
> | `nft` | nftables firewall | `sudo nft list ruleset` |
> | `fail2ban-client` | Inspect Fail2ban | `sudo fail2ban-client status` |

[[#Contents|↑ Contents]]

## 23. Printing and mail

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `lp` | Submit print job | `lp notes.txt` |
> | `lpr` | Submit print job | `lpr notes.txt` |
> | `lpq` | Print queue | `lpq` |
> | `lprm` | Remove print job | `lprm 1` |
> | `lpstat` | Printer status | `lpstat -t` |
> | `cancel` | Cancel print job | `cancel printer-1` |
> | `lpadmin` | Configure printer | `lpadmin --help` |
> | `mail` | Read or send mail | `mail` |
> | `mailq` | Mail queue | `mailq` |
> | `newaliases` | Rebuild aliases | `sudo newaliases` |
> | `sendmail` | Mail submission | `sendmail -bv root` |

[[#Contents|↑ Contents]]

## 24. Graphical environments

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `X` | X server | `X -version` |
> | `xhost` | X access control | `xhost` |
> | `xauth` | X authentication | `xauth list` |
> | `startx` | Start X session | `startx` |
> | `xrandr` | Display configuration | `xrandr --query` |
> | `xdpyinfo` | X display details | `xdpyinfo` |

[[#Contents|↑ Contents]]

## 25. LPIC-2 network services

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `named-checkconf` | Validate BIND config | `named-checkconf` |
> | `named-checkzone` | Validate DNS zone | `named-checkzone example.org zonefile` |
> | `rndc` | Control BIND | `rndc status` |
> | `apache2ctl` | Apache administration | `apache2ctl configtest` |
> | `nginx` | Nginx administration | `nginx -t` |
> | `squid` | Proxy server | `squid -k parse` |
> | `exportfs` | NFS exports | `exportfs -v` |
> | `showmount` | Remote NFS exports | `showmount -e server` |
> | `rpcinfo` | RPC services | `rpcinfo -p localhost` |
> | `smbclient` | SMB client | `smbclient -L localhost -U user` |
> | `testparm` | Validate Samba config | `testparm -s` |
> | `smbpasswd` | Manage Samba password | `sudo smbpasswd -a labuser` |
> | `ldapsearch` | Query LDAP | `ldapsearch -x -H ldap://localhost -b dc=example,dc=org` |
> | `ldapadd` | Add LDAP entries | `ldapadd -x -D cn=admin,dc=example,dc=org -W -f entry.ldif` |
> | `ldapmodify` | Modify LDAP entries | `ldapmodify -x -W -f change.ldif` |
> | `postconf` | Postfix configuration | `postconf -n` |
> | `postqueue` | Postfix queue | `postqueue -p` |
> | `doveconf` | Dovecot configuration | `doveconf -n` |
> | `sshd` | SSH server validation | `sudo sshd -t` |
> | `openvpn` | VPN client/server | `openvpn --version` |
> | `wg` | WireGuard status | `sudo wg show` |
> | `isc-dhcp-server` | DHCP service (package/unit name) | `systemctl status isc-dhcp-server` |

[[#Contents|↑ Contents]]

## 26. Build tools and advanced administration

> [!example]- Command reference
> | Command | Purpose | Example / syntax |
> | --- | --- | --- |
> | `make` | Build software | `make -n` |
> | `gcc` | Compile C | `gcc --version` |
> | `git` | Version control | `git status` |
> | `strace` | Trace system calls | `strace -c ls` |
> | `ld` | Link object files | `ld --version` |
> | `objdump` | Inspect object files | `objdump -p /bin/ls` |
> | `quota` | Show disk quota | `quota -s` |
> | `repquota` | Report quotas | `sudo repquota -a` |
> | `edquota` | Edit quotas | `sudo edquota labuser` |
> | `quotacheck` | Check quota metadata | `quotacheck --help` |
> | `quotaon` | Enable quotas | `quotaon -p -a` |

[[#Contents|↑ Contents]]

## Shell operators and regular expressions

| Operator | Meaning |
| --- | --- |
| `>` / `>>` | Overwrite / append stdout |
| `<` | Redirect stdin |
| `2>` / `2>&1` | Redirect stderr / merge with stdout |
| `\|` | Pipe stdout to next command |
| `&&` / `\|\|` | Run next command on success / failure |
| `;` / `&` | Sequence / background |
| `$(command)` | Command substitution |
| `$?` / `$$` / `$!` | Exit status / shell PID / last background PID |
| `$1` / `$@` / `$#` | First argument / all arguments / argument count |
| `*` / `?` / `[abc]` | Shell glob patterns |
| `^` / `$` / `.` | Regex start / end / any character |
| `[0-9]` / `[^0-9]` | Regex character class / negated class |
| `*` / `+` / `?` | ERE repetition: zero or more / one or more / optional |

## Frequently used options and combinations

| Command | Important options |
| --- | --- |
| ls | `-a` hidden, `-l` long, `-h` human readable, `-R` recursive |
| cp | `-a` archive, `-r` recursive, `-i` prompt, `-p` preserve |
| rm | `-i` prompt, `-r` recursive, `-f` force (dangerous) |
| find | `-name`, `-iname`, `-type`, `-mtime`, `-size`, `-exec`, `-print0` |
| grep | `-i` ignore case, `-v` invert, `-n` line number, `-r` recursive, `-E` extended regex |
| sed | `-n` suppress default output, `-e` expression, `-i` edit in place |
| sort | `-n` numeric, `-r` reverse, `-k` key, `-u` unique |
| tar | `-c` create, `-x` extract, `-t` list, `-f` archive, `-z` gzip, `-J` xz, `-j` bzip2 |
| chmod | `u/g/o/a`, `+/-/=`, `r/w/x`; octal read=4 write=2 execute=1 |
| ps | `aux` BSD full snapshot, `-ef` UNIX full snapshot |
| journalctl | `-b` boot, `-u` unit, `-f` follow, `-p` priority |
| systemctl | `status`, `start`, `stop`, `restart`, `enable`, `disable`, `is-enabled`, `daemon-reload` |
| apt | `update`, `upgrade`, `install`, `remove`, `purge`, `search`, `show` |
| dpkg | `-i` install, `-r` remove, `-P` purge, `-l` list, `-L` files, `-S` owner |
| rpm | `-q` query, `-qa` all, `-ql` files, `-qf` owner, `-V` verify |
| ip | `addr`, `link`, `route`, `neigh` |
| ss | `-t` TCP, `-u` UDP, `-l` listening, `-n` numeric, `-p` process |

```bash
# Count login shells
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -nr
# Largest directories in home
du -h --max-depth=1 ~ | sort -hr | head
# Find large files
find ~ -type f -size +100M -print
# Search recent service errors
journalctl -b -p err --no-pager
# Archive and inspect
tar -czf lab.tar.gz lab/
tar -tzf lab.tar.gz
# Check checksum
sha256sum lab.tar.gz > lab.sha256
sha256sum -c lab.sha256
```

## Configuration files

| Path | Purpose |
| --- | --- |
| `/etc/passwd`, `/etc/shadow`, `/etc/group` | Accounts, password hashes, groups |
| `/etc/fstab` | Persistent mounts |
| `/etc/hosts`, `/etc/resolv.conf`, `/etc/nsswitch.conf` | Name resolution |
| `/etc/netplan/` | Ubuntu network configuration |
| `/etc/apt/sources.list`, `/etc/apt/sources.list.d/` | APT repositories |
| `/etc/default/grub` | GRUB defaults |
| `/etc/systemd/system/` | Local systemd units |
| `/etc/crontab`, `/etc/cron.d/` | System scheduling |
| `/etc/ssh/sshd_config` | SSH server |
| `/etc/sudoers`, `/etc/sudoers.d/` | Privilege delegation |
| `/etc/profile`, `~/.bashrc`, `~/.bash_profile` | Shell initialization |
| `/etc/ld.so.conf.d/` | Shared library paths |
| `/etc/logrotate.conf`, `/etc/rsyslog.conf` | Logging |
| `/proc`, `/sys`, `/dev` | Kernel, devices and process interfaces |
| `/etc/exports`, `/etc/samba/smb.conf` | NFS and Samba |
| `/etc/bind/`, `/etc/apache2/`, `/etc/nginx/` | Network services on Ubuntu |

## Discover commands on your own system

```bash
compgen -c | sort -u > ~/linux-commands.txt
compgen -b | sort
compgen -k | sort
man -k filesystem
man 1 find
man 5 fstab
man 8 mount
```

Official objectives: [LPIC-1](https://www.lpi.org/our-certifications/exam-101-102-objectives/) · [LPIC-2](https://www.lpi.org/our-certifications/exam-201-202-objectives/) · [LPI learning materials](https://learning.lpi.org/en/).
