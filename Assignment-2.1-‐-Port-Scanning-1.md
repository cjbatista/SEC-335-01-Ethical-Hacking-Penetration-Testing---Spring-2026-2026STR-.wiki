<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Port Scanning Lab - Technical Journal</h1>
<h2>Lab Overview</h2>
<p>This lab explores various port scanning techniques using both bash scripting and Nmap. The goal is to understand how port scanning works at the packet level and compare different scanning methodologies.</p>
<hr>
<h2>Deliverable 1: Bash Single Host Single Port Scan</h2>
<h3>Objective</h3>
<p>Capture TCP handshake using bash's <code>/dev/tcp</code> feature with Wireshark.</p>
<h3>Command Used</h3>
<pre><code class="language-bash">bash -c "echo &gt;/dev/tcp/10.0.5.20/80"
</code></pre>
<h3>Wireshark Setup</h3>
<ul>
<li>Interface: <code>wg0</code> (or <code>eth0</code>)</li>
<li>Display Filter: <code>tcp.port == 80</code></li>
</ul>
<h3>Observed Behavior</h3>
<p>The TCP connection establishes a three-way handshake:</p>
<ol>
<li><strong>SYN</strong> - Client initiates connection</li>
<li><strong>SYN/ACK</strong> - Server acknowledges and responds</li>
<li><strong>ACK</strong> - Client completes handshake</li>
<li><strong>FIN/RST</strong> - Connection teardown</li>
</ol>
<h3>Key Takeaway</h3>
<p>The <code>/dev/tcp/host/port</code> feature in bash allows for simple TCP connections without requiring additional tools. This demonstrates the fundamental TCP handshake process.</p>
<hr>
<h2>Deliverable 2: Multi-Host Multi-Port Scanner Script</h2>
<h3>Objective</h3>
<p>Create a bash script that scans multiple hosts across multiple ports with error checking and CSV output.</p>
<h3>Script Features</h3>
<ul>
<li>Parameter validation (requires hostfile and portfile)</li>
<li>File existence checking</li>
<li>Timestamped CSV output</li>
<li>Timeout handling for filtered ports</li>
<li>Real-time display of open ports</li>
<li>Skips blank lines in input files</li>
</ul>
<h3>Usage</h3>
<pre><code class="language-bash">./port_scanner.sh hosts.txt ports.txt
</code></pre>
<h3>Input Files</h3>
<p><strong>hosts.txt</strong> (example):</p>
<pre><code>10.0.5.20
10.0.5.31
10.0.5.22
</code></pre>
<p><strong>ports.txt</strong> (example):</p>
<pre><code>22
80
443
3389
</code></pre>
<h3>Output</h3>
<p>Creates a CSV file named <code>scan_results_YYYYMMDD_HHMMSS.csv</code>:</p>
<pre><code class="language-csv">host,port,status
10.0.5.20,22,OPEN
10.0.5.20,80,CLOSED
10.0.5.31,3389,OPEN
</code></pre>
<h3>Script Code</h3>
<pre><code class="language-bash">#!/bin/bash
# Port Scanner Script
# Usage: ./port_scanner.sh &lt;hostfile&gt; &lt;portfile&gt;

if [ $# -ne 2 ]; then
    echo "Usage: $0 &lt;hostfile&gt; &lt;portfile&gt;"
    exit 1
fi

hostfile="$1"
portfile="$2"

if [ ! -f "$hostfile" ]; then
    echo "Error: Host file '$hostfile' not found."
    exit 2
fi

if [ ! -f "$portfile" ]; then
    echo "Error: Port file '$portfile' not found."
    exit 3
fi

timestamp=$(date +"%Y%m%d_%H%M%S")
outfile="scan_results_$timestamp.csv"

echo "host,port,status" &gt; "$outfile"

while read -r host; do
    [ -z "$host" ] &amp;&amp; continue
    while read -r port; do
        [ -z "$port" ] &amp;&amp; continue
        timeout 0.1 bash -c "echo &gt;/dev/tcp/$host/$port" 2&gt;/dev/null
        if [ $? -eq 0 ]; then
            echo "$host,$port,OPEN" | tee -a "$outfile"
        else
            echo "$host,$port,CLOSED" &gt;&gt; "$outfile"
        fi
    done &lt; "$portfile"
done &lt; "$hostfile"

echo "Scan complete. Results saved to $outfile"
</code></pre>
<h3>Code Explanation</h3>
<p>The script uses nested loops to iterate through hosts and ports, attempting connections via <code>/dev/tcp</code>. A timeout prevents hanging on filtered ports.</p>
<hr>
<h2>Deliverable 3: Understanding /dev/tcp</h2>
<h3>Question</h3>
<p>What is <code>/dev/tcp/host/port</code>? Can you find this file in Kali?</p>
<h3>Answer</h3>
<p><code>/dev/tcp/host/port</code> is <strong>not</strong> an actual file on the filesystem. It is a special bash feature (implemented in bash itself) that allows TCP connections to be established using file redirection syntax.</p>
<p>When bash sees <code>/dev/tcp/host/port</code>, it:</p>
<ol>
<li>Resolves the hostname</li>
<li>Opens a TCP socket connection to the specified host and port</li>
<li>Returns a file descriptor that can be read from or written to</li>
</ol>
<p>This is a <strong>bash built-in feature</strong>, not a device file in <code>/dev/</code>. If you look in the <code>/dev/</code> directory, you won't find <code>tcp/</code> subdirectories because they're created dynamically by bash when referenced.</p>
<h3>Verification</h3>
<pre><code class="language-bash">ls /dev/tcp  # This will fail - directory doesn't exist
echo &gt;/dev/tcp/google.com/80  # This works - bash handles it internally
</code></pre>
<hr>
<h2>Deliverable 4: Nmap Default Scan</h2>
<h3>Command</h3>
<pre><code class="language-bash">sudo nmap 10.0.5.31
</code></pre>
<h3>Behavior</h3>
<p>The default Nmap scan performs:</p>
<ol>
<li>
<p><strong>Host Discovery Phase:</strong></p>
<ul>
<li>ICMP echo request (ping)</li>
<li>SYN packets to ports 80 and 443</li>
<li>ICMP timestamp request</li>
</ul>
</li>
<li>
<p><strong>Port Scanning Phase:</strong></p>
<ul>
<li>SYN scan of the top 1000 most common TCP ports</li>
</ul>
</li>
</ol>
<h3>Results</h3>
<pre><code>Starting Nmap 7.95 ( https://nmap.org )
Nmap scan report for 10.0.5.31
Host is up (0.0020s latency).
Not shown: 997 filtered tcp ports
PORT     STATE SERVICE
22/tcp   open  ssh
443/tcp  open  https
3389/tcp open  ms-wbt-server

Nmap done: 1 IP address (1 host up) scanned in 4.90 seconds
</code></pre>
<h3>Wireshark Observations</h3>
<ul>
<li>Multiple ICMP packets for host discovery</li>
<li>SYN packets to various ports</li>
<li>SYN/ACK responses from open ports</li>
<li>RST responses from closed ports</li>
</ul>
<hr>
<h2>Deliverable 5: Analyzing Open Port in Wireshark</h2>
<h3>Objective</h3>
<p>Find an open port from the Nmap scan and analyze the SYN scan sequence in Wireshark.</p>
<h3>Port Analyzed</h3>
<p>Port 22 (SSH)</p>
<h3>Wireshark Filter Used</h3>
<pre><code>tcp.port == 22 &amp;&amp; tcp.flags.syn == 1
</code></pre>
<h3>Packet Sequence Observed</h3>
<ol>
<li><strong>SYN</strong> - <code>10.0.17.21 → 10.0.5.31 [SYN] Seq=0 Win=1024</code></li>
<li><strong>SYN/ACK</strong> - <code>10.0.5.31 → 10.0.17.21 [SYN, ACK] Seq=0 Ack=1 Win=64000</code></li>
<li><strong>RST</strong> - <code>10.0.17.21 → 10.0.5.31 [RST] Seq=1 Win=0</code></li>
</ol>
<h3>Analysis</h3>
<p>The <strong>SYN/ACK</strong> response proves that port 22 is <strong>OPEN</strong>. The server is listening and willing to accept connections. Nmap immediately sends a <strong>RST</strong> (reset) packet to tear down the connection without completing the handshake, making this a "stealth" or "half-open" scan.</p>
<h3>TCP Flags Expanded</h3>
<p>When examining the packet details:</p>
<ul>
<li>☑ SYN flag set</li>
<li>☑ ACK flag set</li>
<li>☐ RST flag not set (in the SYN/ACK packet)</li>
<li>☐ FIN flag not set</li>
</ul>
<p>This clearly indicates the port is accepting connections.</p>
<hr>
<h2>Deliverable 6: Comparing Default vs Single Port Scan</h2>
<h3>Scans Compared</h3>
<ol>
<li><code>sudo nmap 10.0.5.31</code> (default scan)</li>
<li><code>sudo nmap 10.0.5.31 -p 3389</code> (single port scan)</li>
</ol>
<h3>Differences Observed</h3>
<h4>Default Scan (<code>sudo nmap 10.0.5.31</code>)</h4>
<ul>
<li><strong>Host Discovery:</strong> ICMP echo, SYN to 80/443, ICMP timestamp</li>
<li><strong>Port Scanning:</strong> Scans 1000 most popular ports</li>
<li><strong>Packet Count:</strong> Very high (host discovery + 1000 port probes)</li>
<li><strong>Time:</strong> 4.90 seconds</li>
<li><strong>Use Case:</strong> General reconnaissance</li>
</ul>
<h4>Single Port Scan (<code>sudo nmap 10.0.5.31 -p 3389</code>)</h4>
<ul>
<li><strong>Host Discovery:</strong> ICMP echo, SYN to 80/443, ICMP timestamp (same)</li>
<li><strong>Port Scanning:</strong> Only scans port 3389</li>
<li><strong>Packet Count:</strong> Low (host discovery + 3 packets for port scan)</li>
<li><strong>Time:</strong> 0.16 seconds</li>
<li><strong>Use Case:</strong> Targeted port verification</li>
</ul>
<h3>Wireshark Filter for Port 3389</h3>
<pre><code>tcp.port == 3389
</code></pre>
<h3>Key Observation</h3>
<p>Both scans perform the same host discovery process. The difference is in the port scanning phase: the default scan checks 1000 ports while the single port scan only checks port 3389. The instruction note "anything else is part of the default host discovery process" refers to the ICMP and preliminary SYN packets that appear before the actual port scanning.</p>
<hr>
<h2>Deliverable 7: Limiting Host Discovery with -Pn</h2>
<h3>Command</h3>
<pre><code class="language-bash">sudo nmap 10.0.5.31 -p 3389 -Pn
</code></pre>
<h3>Purpose of -Pn Flag</h3>
<p>The <code>-Pn</code> flag tells Nmap to <strong>skip the host discovery phase</strong> and assume the host is up. This eliminates:</p>
<ul>
<li>ICMP echo requests</li>
<li>SYN packets to ports 80 and 443</li>
<li>ICMP timestamp requests</li>
</ul>
<h3>Result</h3>
<p><strong>Exactly 3 packets</strong> are generated:</p>
<ol>
<li><strong>SYN</strong> to port 3389</li>
<li><strong>SYN/ACK</strong> response (port is open)</li>
<li><strong>RST</strong> to close the connection</li>
</ol>
<h3>Wireshark Display</h3>
<p>With filter <code>tcp.port == 3389</code> or <code>ip.addr == 10.0.5.31</code>, only the three-packet SYN scan sequence is visible.</p>
<h3>Comparison</h3>

Scan Type | Host Discovery | Port Scan | Total Packets
-- | -- | -- | --
nmap -p 3389 | Yes (multiple) | 3 packets | Many
nmap -p 3389 -Pn | No | 3 packets | 3 only


<h3>Use Case</h3>
<p>The <code>-Pn</code> flag is useful when:</p>
<ul>
<li>You know the host is up</li>
<li>Host discovery is blocked by firewall</li>
<li>You want minimal network footprint</li>
<li>Speed is critical</li>
</ul>
<hr>
<h2>Deliverable 8: Source Code Repository</h2>
<h3>Files Created</h3>
<ol>
<li><strong>port_scanner.sh</strong> - Multi-host, multi-port scanner script</li>
<li><strong>README.md</strong> - Documentation for the repository</li>
</ol>
<h3>Script Highlights</h3>
<ul>
<li>Uses bash's <code>/dev/tcp</code> feature for TCP connections</li>
<li>CSV output format for easy analysis</li>
<li>Error checking for missing files</li>
<li>Timeout handling to prevent hanging</li>
<li>Timestamped output files</li>
</ul>
<hr>
<h2>Key Concepts Learned</h2>
<h3>1. /dev/tcp Feature</h3>
<ul>
<li>Bash-specific pseudo-device for TCP connections</li>
<li>Not an actual file, but a bash built-in</li>
<li>Useful for quick network testing without additional tools</li>
</ul>
<h3>2. TCP Three-Way Handshake</h3>
<ul>
<li><strong>SYN</strong> - Synchronize, initiates connection</li>
<li><strong>SYN/ACK</strong> - Acknowledgment that port is open</li>
<li><strong>ACK</strong> - Completes handshake</li>
</ul>
<h3>3. SYN Scan (Half-Open Scan)</h3>
<ul>
<li>Sends SYN, receives SYN/ACK, sends RST</li>
<li>Never completes TCP handshake</li>
<li>More stealthy than full connect scan</li>
<li>Requires root/sudo privileges for raw packet sending</li>
</ul>
<h3>4. Nmap Scan Types</h3>
<ul>
<li><strong>Default Scan:</strong> Host discovery + 1000 ports</li>
<li><strong>Single Port Scan:</strong> Host discovery + specified port</li>
<li><strong>-Pn Scan:</strong> No host discovery, direct port scan</li>
</ul>
<h3>5. Port States</h3>
<ul>
<li><strong>OPEN</strong> - Service listening, SYN/ACK received</li>
<li><strong>CLOSED</strong> - No service listening, RST received</li>
<li><strong>FILTERED</strong> - Firewall blocking, no response</li>
</ul>
<h3>6. Wireshark Analysis</h3>
<ul>
<li>Display filters help isolate relevant traffic</li>
<li>TCP flags indicate connection state</li>
<li>Packet timing reveals scan patterns</li>
</ul>
<hr>
<h2>Reflection</h2>
<h3>Challenges</h3>
<p>The most challenging part was <strong>Deliverable 2</strong> - creating the multi-host, multi-port scanner with proper error checking. Finding the right balance between comprehensive error handling and script simplicity required iteration. The timeout handling was particularly important to prevent the script from hanging on filtered ports.</p>

<h2>Additional Notes</h2>
<h3>Common Nmap Flags Reference</h3>
<pre><code class="language-bash">-p &lt;port&gt;          # Scan specific port(s)
-Pn                # Skip host discovery
-sV                # Version detection
-A                 # Aggressive scan (OS, version, scripts, traceroute)
-T&lt;0-5&gt;            # Timing template (higher = faster)
--top-ports &lt;n&gt;    # Scan top N most common ports
-oN &lt;file&gt;         # Save output to normal file
</code></pre>
<h3>Wireshark Display Filters</h3>
<pre><code>tcp.port == 22                           # Filter by port
ip.addr == 10.0.5.31                     # Filter by IP
tcp.flags.syn == 1                       # Show only SYN packets
tcp.flags.syn == 1 &amp;&amp; tcp.flags.ack == 1 # Show only SYN/ACK packets
ip.addr == 10.0.5.31 &amp;&amp; tcp.port == 3389 # Combined filter
</code></pre>

<ul>
<li>GNU Bash Manual – Redirections and special <code>/dev/tcp</code> and <code>/dev/udp</code> files https://www.gnu.org/software/bash/manual/</li>
<li>Linux Documentation Project (TLDP) – Advanced Bash Scripting Guide https://tldp.org/LDP/abs/html/</li>
<li>Stack Overflow discussions on Bash <code>/dev/tcp</code> behavior and port scanning logic</li>
<li>SEC335 course material and instructor examples</li>
<li>Linux <code>timeout(1)</code> man page (<code>man timeout</code>)</li>
</ul>
<hr>
