# DNS Enumeration Lab - Week 3

## Overview
This lab focused on DNS enumeration techniques used in penetration testing.
We used bash scripting, nslookup, nmap, and dig to discover and enumerate
DNS servers on the 10.0.5.0/24 network.

---

## Part 1 - Bash Port Scanner for DNS

### Goal
Scan 10.0.5.0/24 for open port 53 (DNS) using bash /dev/tcp

### Script - dnsscanner.sh
```bash
#!/bin/bash

# Usage: ./dnsscanner.sh 10.0.5 53

network=$1
port=$2

echo "host, port, status"

for octet in $(seq 1 254); do
    host="${network}.${octet}"
    timeout 0.1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null
    if [ $? -eq 0 ]; then
        echo "$host, $port, OPEN"
    fi
done
```

### Run it
```bash
./dnsscanner.sh 10.0.5 53
```

### Results
Found two DNS servers:
- 10.0.5.2 (firewall - ignore)
- 10.0.5.22 (target DNS server)

### Mistakes Made
- Original script from lab 2.1 read hosts and ports from files.
  Had to revise to take a network prefix and port as arguments
- Initially the script printed OPEN and CLOSED for every host.
  Fixed by removing the else block so only OPEN ports are shown

---

## Part 2 - Reverse Lookup Script

### Goal
Write a bash script that performs reverse DNS lookups across a /24
using a specific DNS server

### Script - reverselookup.sh
```bash
#!/bin/bash

networkprefix=$1
DNSserver=$2

echo "IP, Name"

for host in ${networkprefix}.{1..254}; do
    name=$(nslookup $host $DNSserver 2>/dev/null | grep "name = " \
    | awk '{print $4}' | sed 's/\.$//')
    if [ -n "$name" ]; then
        echo "$host, $name"
    fi
done
```

### Run it
```bash
./reverselookup.sh 10.0.5 10.0.5.22
```

### Mistakes Made
- Had spaces inside the brace expansion which broke bash:
```bash
# BROKEN
for host in ${networkprefix}. {1 .. 254}; do

# FIXED
for host in ${networkprefix}.{1..254}; do
```
- Spaces inside `{1..254}` prevent bash from expanding the range.
  The prefix and brace expansion also need to be joined with no space.

---

## Part 3 - NMAP DNS Enumeration

### Goal
Use nmap to find DNS servers with:
- Skip host discovery
- Grepable output
- Only scan port 53
- Only show open ports

### Command
```bash
nmap -Pn -p 53 --open -oG dns-servers2.txt 10.0.5.0/24
```

### Parse the output for unique IPs
```bash
grep "53/open" dns-servers2.txt | awk '{print $2}' | sort -u
```

### Results
Confirmed same two DNS servers found in bash scan:
- 10.0.5.2
- 10.0.5.22

---

## Part 4 - NMAP Reverse Lookup

### Goal
Use nmap -sL with a specific DNS server to do reverse lookups

### Command
```bash
nmap -sL --dns-servers 10.0.5.22 10.0.5.0/24 | grep "(" | awk '{print $5, $6}'
```

### What each part does
- `-sL` list targets only, no actual scan
- `--dns-servers 10.0.5.22` force lookups through our DNS server
- `grep "("` only grab lines with a resolved hostname
- `awk '{print $5, $6}'` print hostname and IP

---

## Part 5 - Zone Transfer

### Goal
Attempt a zone transfer against zonetransfer.me (intentionally vulnerable DNS)

### Step 1 - Find name servers
```bash
nslookup -type=NS zonetransfer.me
```

### Step 2 - Attempt zone transfer
```bash
dig axfr zonetransfer.me @nsztm1.digi.ninja | tee zt.txt
```

### Step 3 - Parse hostname and IP from results
```bash
cat zt.txt | grep -E "\sA\s" | awk '{print $1","$5}' | grep -v ";"
```

### Sample Output
```
zonetransfer.me.,5.196.105.14
email.zonetransfer.me.,74.125.206.26
home.zonetransfer.me.,127.0.0.1
office.zonetransfer.me.,4.23.39.254
vpn.zonetransfer.me.,174.36.59.154
www.zonetransfer.me.,5.196.105.14
```

### Key Takeaway
A misconfigured DNS server that allows zone transfers exposes the
entire DNS zone - every hostname and IP address on the network.
This is a critical misconfiguration in real environments.

---

## Git / GitHub Issues Encountered

This section documents the real problems hit during the lab when
pushing code to GitHub.

### Problem 1 - Wrong URL (single vs triple dashes)
The repo URL has triple dashes before "Spring":
```
# WRONG
SEC-335-01-Ethical-Hacking-Penetration-Testing-Spring-2026-2026STR-

# CORRECT
SEC-335-01-Ethical-Hacking-Penetration-Testing---Spring-2026-2026STR-
```

### Problem 2 - GitHub no longer accepts passwords
GitHub removed password authentication for git operations.
A Personal Access Token (PAT) is required instead.
- Go to GitHub → Settings → Developer Settings → Tokens (classic)
- Check the `repo` checkbox
- Use the token as your password when pushing


## Key Takeaways
- DNS is a major source of intel during penetration testing
- Bash /dev/tcp can port scan without any extra tools
- nmap -sL performs passive DNS enumeration
- Zone transfers on misconfigured servers expose entire network maps
- Always use single quotes in zsh when URLs contain special characters
- Never expose GitHub tokens publicly - revoke immediately if exposed