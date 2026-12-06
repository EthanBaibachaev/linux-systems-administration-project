# Linux Systems Administration Project

## 📌 Project Overview

Hands-on Linux administration in an Ubuntu command-line environment, covering **file management, scripting, process control, user and group administration, file permissions, network diagnostics, and log review**.

🚀 **Key Highlights:**

- Created, modified, and deleted **groups and user accounts** and verified each change with `getent` and `grep`
- Set **file permissions and ownership** with `chmod`, `chown`, and `chgrp`
- Wrote and tested **Bash scripts** using `read`, `if/else` tests, and `while` and `for` loops
- Controlled **processes** and reviewed **authentication logs** and **network configuration**

---

## 🔧 What I Built

- Navigated the filesystem with absolute and relative paths and managed files and directories with `ls`, `cp`, `mv`, `rm`, and `mkdir`, using wildcards to target groups of files.
- Created and extracted `tar` archives and compressed files with `gzip`, `bzip2`, `xz`, and `zip`, comparing the resulting file sizes.
- Redirected standard output and standard error with `>`, `>>`, `2>`, and `2>&1`, and filtered text with pipes, `tr`, `cut`, `sort`, `head`, `tail`, and `grep` (including extended regular expressions).
- Edited files in `vi` and wrote Bash scripts using `read`, `if/else` tests, and `while` and `for` loops, then made them executable and ran them from `~/bin` on the `$PATH`.
- Controlled processes with background jobs, `fg`, `bg`, `kill`, `killall`, `pkill`, and `top`, and customized `ps` output sorted by memory use.
- Inspected hardware and system resources with `lscpu`, `lspci`, `lsusb`, `lsmod`, `free`, and `fdisk -l`.
- Checked network configuration with `ifconfig`, `route`, `dig` (forward and reverse lookups), `netstat`, and `ss`, and confirmed SSH listening on port 22.
- Reviewed login and authentication activity with `who`, `w`, `last`, and `/var/log/auth.log` after generating failed SSH attempts on localhost.
- Created, modified, and deleted groups and user accounts with `groupadd`, `groupmod`, `groupdel`, `useradd`, `usermod`, `passwd`, and `userdel`, and verified each change with `getent` and `grep`.
- Changed default new-user settings with `useradd -D` and `/etc/default/useradd`.
- Set file and directory permissions with symbolic and octal `chmod`, resolved a script "Permission denied" error, and changed ownership with `chown` and `chgrp`.
- Identified special permissions in `ls -l` output: the sticky bit on `/tmp` and `/var/tmp`, setuid on `/usr/bin/passwd`, and setgid on `/usr/bin/wall`.
- Created and removed hard links and symbolic links with `ln` and `ln -s`, using inode numbers and link counts to verify their behavior, including a symbolic link to `/proc`.
- Used `su` and `sudo` for privileged commands and confirmed that `/etc/shadow` is restricted to root.

---

## 🛠 Tools Used

✔ **Ubuntu Linux & Bash** - Command-line environment and scripting  
✔ **vi** - Text editing  
✔ **grep, tr, cut, sort** - Text processing and filtering  
✔ **tar, gzip, bzip2, xz, zip** - Archiving and compression  
✔ **ps, top, kill** - Process management  
✔ **ifconfig, route, dig, netstat, ss** - Network diagnostics  
✔ **useradd, usermod, groupadd, passwd** - User and group administration  
✔ **chmod, chown, chgrp** - File permissions and ownership  
✔ **ln** - Hard and symbolic links  
✔ **su, sudo** - Privileged access

---

## 📸 Screenshot Evidence

> 💾 **[Download Screenshots PDF](docs/linux-systems-administration-project-screenshots.pdf)**

The PDF shows command output for file management, archiving, scripting, process control, hardware and network checks, log review, user and group administration, permission changes, and file links.

---

## ✅ Skills Demonstrated

✅ Linux command-line administration  
✅ User and group management  
✅ File permissions and ownership  
✅ Special permissions (setuid, setgid, sticky bit)  
✅ Hard and symbolic links  
✅ Bash scripting fundamentals  
✅ Process management  
✅ Log review and login auditing  
✅ Network diagnostics (DNS lookups, listening ports)  
✅ Text processing with pipes and regular expressions  
✅ Archiving and compression  
✅ Troubleshooting and documentation
