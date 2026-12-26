# Linux for Blue Team

**Platform:** LetsDefend | **Path:** Career Switch | **Status:** Completed (13 lessons + quiz)
**Goal:** Get comfortable in the Linux terminal, because most servers and many security tools run on Linux.

---

## 1. Introduction to Linux
Linux is an open-source operating system built around the **kernel**, packaged as **distributions** (Ubuntu, Debian, Kali, CentOS/RHEL). You work with it mostly through a **shell** (usually bash). It runs most web servers, cloud systems, and security tooling.

## 2. File System Hierarchy
Everything starts at `/` (root), and "everything is a file."
| Path | Purpose |
|------|---------|
| `/etc` | System and application configuration |
| `/home`, `/root` | User home folders (`/root` is the admin's) |
| `/var/log` | Log files (key for investigations) |
| `/tmp` | Temporary files (attackers like it) |
| `/bin`, `/sbin`, `/usr` | Programs and tools |
| `/dev`, `/proc` | Devices and live process/system info |
| `/opt`, `/mnt` | Optional software, mounted drives |

## 3-4. Basic Terminal Commands
| Command | What it does |
|---------|--------------|
| `pwd`, `cd`, `ls -la` | Where am I, move, list files (incl. hidden, with permissions) |
| `cat`, `less`, `head`, `tail -f` | Read files; `tail -f` follows a log live |
| `grep` | Search text (`grep "Failed" auth.log`) |
| `find` | Find files by name, owner, time, and more |
| `cp`, `mv`, `rm`, `mkdir`, `touch` | Copy, move/rename, delete, create |
| `wc`, `sort`, `uniq`, `cut`, `awk`, `sed` | Process and filter text |
| `man <cmd>` | Built-in manual |

**Pipes** (`|`) chain commands, and **redirects** (`>`, `>>`) save output. For example: `grep "Failed password" auth.log | wc -l` counts failed logins.

## 5. Permissions Management
`ls -l` shows something like `-rwxr-xr--`: type, then **user / group / others** permissions.
- `r` = read (4), `w` = write (2), `x` = execute (1), so `755` = `rwxr-xr-x`
- `chmod` changes permissions, `chown` changes ownership
- **SUID bit:** a program runs with its *owner's* privileges (risky if abused)

**Red flags:** files set to `777`, unexpected SUID programs, world-writable scripts.

## 6. User Management and Groups
- Users live in `/etc/passwd`, password hashes in `/etc/shadow`, groups in `/etc/group`
- Commands: `useradd`, `usermod`, `passwd`, `su`, `sudo`, `id`, `whoami`, `last`
- **UID 0 = root.** A non-root account with UID 0 is a major red flag.

## 7. Archive File Formats
`tar` bundles files, `gzip` compresses; `zip`/`unzip` also common.
- Create: `tar -czvf backup.tar.gz folder/` / Extract: `tar -xzvf backup.tar.gz`

**Why it matters:** attackers often compress stolen data before exfiltrating it.

## 8. Process Management
`ps aux` (list processes), `top`/`htop` (live view), `kill <PID>` / `kill -9 <PID>` (stop), `pgrep`, and `/proc/<PID>` for details. Look for odd names, unexpected users, and high resource use.

## 9. Network Management
`ip a` (interfaces), `ss -tulpn` or `netstat` (listening ports and owning programs), `ping`, `traceroute`, `dig`/`nslookup`, `curl`, `wget`. Config files include `/etc/hosts` and `/etc/resolv.conf`.

## 10. Package Management
Debian/Ubuntu use `apt` (and `dpkg`); RHEL/CentOS use `dnf`/`yum` (and `rpm`). They install, update, and remove software. Unknown packages or strange repositories are suspicious.

## 11. Service Management
`systemctl status|start|stop|enable|disable <service>` controls **systemd** services; `journalctl` reads their logs.

## 12. Scheduled Tasks
**cron** runs jobs on a schedule. View with `crontab -l`; system jobs live in `/etc/crontab`, `/etc/cron.d/`, and `/var/spool/cron`. A cron line has five time fields (minute, hour, day, month, weekday) followed by the command.

---

## Blue team extra: where to look first on a Linux host
- **Persistence:** cron jobs, systemd services, new users, SSH keys in `~/.ssh/authorized_keys`
- **Logs:** `/var/log/auth.log` (Debian/Ubuntu) or `/var/log/secure` (RHEL) for logins and `sudo`, plus `/var/log/syslog`

## Course reflections

### Takeaways
- Linux logs and configs are plain text, so `grep`, `tail`, `awk`, and pipes become investigation tools.
- Reading `ls -l` permissions quickly lets me spot risky files like `777` or unexpected SUID programs.
- Quick checks for a possible compromise: new users (especially UID 0), odd cron jobs, unknown services, and unexpected listening ports (`ss -tulpn`).
- Linux persistence mirrors Windows: **cron and systemd** are the equivalents of scheduled tasks and services.
- Knowing where logs live (`/var/log`) is half of any Linux investigation.

## Related notes
- [Windows Fundamentals](../02-windows-fundamentals/README.md)
- [Network Protocols](../04-network-protocols/README.md)
