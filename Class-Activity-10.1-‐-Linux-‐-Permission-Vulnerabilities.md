# Linux Permission Vulnerabilities — SUID & World-Writable Files

## Understanding SUID

The SUID (Set User ID) bit allows a program to run with the **owner's permissions** 
rather than the permissions of the user who launched it. If root owns a SUID binary, 
anyone who runs it executes it as root — making misconfigured SUID files a major 
privilege escalation risk.

SUID shows up as an `s` in the owner execute position:
-rwsr-xr-x

The leading `4` in octal notation indicates SUID (e.g., `4755`).

## SUID Commands

| Task | Command |
|------|---------|
| Compile C program | `gcc effective_user.c -o effective_user` |
| View permissions (long) | `ls -l effective_user` |
| View permissions (octal) | `stat effective_user` |
| Change owner to root | `sudo chown root effective_user` |
| Change group to root | `sudo chgrp root effective_user` |
| Set SUID bit | `sudo chmod u+s effective_user` |
| **Find all SUID files** | `find / -perm -4000 -print 2>/dev/null` |

## World-Writable Files

A world-writable file can be modified by **any user** on the system. If a 
security-relevant file (like a config or script) is world-writable, an attacker 
could modify it to escalate privileges or persist on the system.

## World-Writable Commands

| Task | Command |
|------|---------|
| Create world-writable file | `sudo chmod o+w /etc/filename.txt` |
| Find world-writable in /etc | `find /etc -type f -perm -002 2>/dev/null` |
| **Find world-writable system-wide** | `find / -type f -perm /o+w 2>/dev/null \| grep -v "^/proc\|^/sys"` |

## Notes
- Always pipe errors to `/dev/null` with `2>/dev/null` to suppress permission denied messages
- Exclude `/proc` and `/sys` when searching system-wide to avoid false positives
- These techniques are commonly used in **CTFs and penetration testing** for privilege escalation