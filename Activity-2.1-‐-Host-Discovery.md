<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Activity 2.1 - Host Discovery</h1>
<p><strong>What I did:</strong> Learned how to find active computers on a network using different tools.</p>
<p><strong>Target:</strong> Look for computers with IP addresses from 10.0.5.2 to 10.0.5.50</p>
<hr>
<h2>Part 1: Using Ping Script</h2>
<h3>What I Was Supposed To Do</h3>
<p>Make a script that pings a bunch of IP addresses and saves the results.</p>
<h3>My First Try (Had Errors!)</h3>
<p>I made a file called <code>ipsweep.sh</code>:</p>
<pre><code class="language-bash">#!/bin/bash

for ip in 10.0.5.{2..50}; do
    ping -c 1 -W 1 $ip | grep "64 bytes" &gt; /dev/null
    if [ $? -eq 0]; then
        echo "$ip is UP"
    fi
done
</code></pre>
<h3>The Error I Got</h3>
<pre><code>./ipsweep.sh: line 7: [: missing `]'
</code></pre>
<p><strong>What was wrong:</strong> I forgot a space before the <code>]</code> on this line:</p>
<pre><code class="language-bash">if [ $? -eq 0]; then    # WRONG
</code></pre>
<h3>How I Fixed It</h3>
<p>Added a space:</p>
<pre><code class="language-bash">if [ $? -eq 0 ]; then    # RIGHT
</code></pre>
<p><strong>The Rule:</strong> Always put spaces around the brackets like this: <code>[ stuff ]</code></p>
<h3>My Working Script</h3>
<pre><code class="language-bash">#!/bin/bash

for ip in 10.0.5.{2..50}; do
    ping -c 1 -W 1 $ip | grep "64 bytes" &gt; /dev/null
    if [ $? -eq 0 ]; then
        echo "$ip" &gt;&gt; sweep.txt
    fi
done
</code></pre>
<p><strong>What changed:</strong></p>
<ul>
<li>Fixed the space problem</li>
<li>Changed it to save IPs to <code>sweep.txt</code> instead of just printing them</li>
</ul>
<h3>Running It</h3>
<pre><code class="language-bash">chmod +x ipsweep.sh
./ipsweep.sh
cat sweep.txt
</code></pre>
<p><strong>Result:</strong> The file was empty because no computers responded.</p>
<hr>
<h2>Part 2: Using fping</h2>
<h3>What I Was Supposed To Do</h3>
<p>Use a faster tool called fping to do the same thing.</p>
<h3>The Command</h3>
<pre><code class="language-bash">fping -a -g 10.0.5.2 10.0.5.50 2&gt;/dev/null &gt; sweep.txt
</code></pre>
<p><strong>What this means:</strong></p>
<ul>
<li><code>fping</code> = The program</li>
<li><code>-a</code> = Only show computers that are alive</li>
<li><code>-g</code> = Check a range of IPs</li>
<li><code>10.0.5.2 10.0.5.50</code> = Start and end</li>
<li><code>2&gt;/dev/null</code> = Hide error messages</li>
<li><code>&gt; sweep.txt</code> = Save results to file</li>
</ul>
<h3>Checking Results</h3>
<pre><code class="language-bash">cat sweep.txt
</code></pre>
<p><strong>Result:</strong> Empty file again. No computers found.</p>
<h3>Why fping is Better Than ping</h3>
<ul>
<li><strong>Way faster</strong> - pings all IPs at once instead of one at a time</li>
<li><strong>Simpler</strong> - don't need to write a loop</li>
</ul>
<hr>
<h2>Part 3: Using nmap and Wireshark</h2>
<h3>What I Was Supposed To Do</h3>
<p>Use nmap to scan one computer and watch what happens with Wireshark.</p>
<h3>Step 1: Started Wireshark</h3>
<pre><code class="language-bash">sudo wireshark
</code></pre>
<ul>
<li>Clicked on <code>eth0</code> to start capturing packets</li>
<li>Left it running</li>
</ul>
<h3>Step 2: Ran nmap</h3>
<p>Opened new terminal window:</p>
<pre><code class="language-bash">sudo nmap -sn 10.0.5.21
</code></pre>
<h3>Step 3: Looked at Wireshark</h3>
<p>I saw these packets:</p>
<ol>
<li><strong>ARP</strong> - Asking "who has 10.0.5.21?"</li>
<li><strong>ICMP ping</strong> - Standard ping request</li>
<li><strong>TCP to port 443</strong> - Trying HTTPS port</li>
<li><strong>TCP to port 80</strong> - Trying HTTP port</li>
<li><strong>ICMP timestamp</strong> - Another type of ping</li>
<li><strong>Replies came back</strong> - The computer answered!</li>
</ol>
<h3>What I Learned</h3>
<p>nmap tries <strong>5 different ways</strong> to find computers:</p>
<ol>
<li>ARP (works on local network)</li>
<li>Regular ping</li>
<li>Timestamp ping</li>
<li>Check port 80 (websites)</li>
<li>Check port 443 (secure websites)</li>
</ol>
<p><strong>Why?</strong> If one method is blocked, another might work!</p>
<hr>
<h2>Part 4: Comparing the Tools</h2>
<h3>What Protocols and Ports Were Used?</h3>
<p><strong>ping and fping:</strong></p>
<ul>
<li>Only uses: ICMP (ping)</li>
<li>Ports: None</li>
</ul>
<p><strong>nmap:</strong></p>
<ul>
<li>Uses: ARP, ICMP, and TCP</li>
<li>Ports: 80 and 443</li>
</ul>
<h3>Which is Better?</h3>
<p><strong>ping/fping:</strong></p>
<ul>
<li>✅ Faster</li>
<li>✅ Simpler</li>
<li>❌ Only one method (if blocked, fails)</li>
</ul>
<p><strong>nmap:</strong></p>
<ul>
<li>✅ More reliable (tries multiple methods)</li>
<li>✅ Finds computers even when ping is blocked</li>
<li>❌ Slower</li>
<li>❌ Easier to detect</li>
</ul>
<p><strong>Example:</strong> Many networks block ping but allow websites. nmap would still find computers by checking port 80/443, but ping would fail.</p>
<hr>
<h2>Part 5: nmap Script</h2>
<h3>What I Was Supposed To Do</h3>
<p>Make a script that uses nmap on the whole range and saves IPs to <code>sweep3.txt</code>.</p>
<h3>The Command</h3>
<pre><code class="language-bash">nmap -sn 10.0.5.2-50 | grep "Nmap scan report" | awk '{print $5}' &gt; sweep3.txt
</code></pre>
<p><strong>Breaking it down:</strong></p>
<ul>
<li><code>nmap -sn 10.0.5.2-50</code> = Scan all IPs from .2 to .50</li>
<li><code>grep "Nmap scan report"</code> = Only keep lines with results</li>
<li><code>awk '{print $5}'</code> = Grab the IP address (5th word)</li>
<li><code>&gt; sweep3.txt</code> = Save to file</li>
</ul>
<h3>Checking Results</h3>
<pre><code class="language-bash">cat sweep3.txt
</code></pre>
<p><strong>Result:</strong> Empty file. No computers found.</p>
<hr>
<h2>Summary</h2>
<h3>Tools I Used</h3>

Tool | Speed | How it Works | Best For
-- | -- | -- | --
ping | Slow | One IP at a time | Quick tests
fping | Fast | All IPs at once | Fast scans
nmap | Medium | Tries 5 different ways | Finding hidden computers


<h3>What I Learned</h3>
<ol>
<li><strong>Spaces matter in bash!</strong> Always use <code>[ space stuff space ]</code></li>
<li><strong>fping is faster than ping</strong> because it works in parallel</li>
<li><strong>nmap is smarter than ping</strong> because it tries multiple methods</li>
<li><strong>No results is okay</strong> - it just means no computers were there</li>
<li><strong>Different tools for different jobs</strong> - use the right tool for what you need</li>
</ol>
<h3>The Commands I Need to Remember</h3>
<p>Find computers with ping:</p>
<pre><code class="language-bash">for ip in 10.0.5.{2..50}; do ping -c 1 -W 1 $ip | grep "64 bytes" &amp;&amp; echo "$ip"; done &gt; sweep.txt
</code></pre>
<p>Find computers with fping:</p>
<pre><code class="language-bash">fping -a -g 10.0.5.2 10.0.5.50 2&gt;/dev/null &gt; sweep.txt
</code></pre>
<p>Find computers with nmap:</p>
<pre><code class="language-bash">nmap -sn 10.0.5.2-50 | grep "Nmap scan report" | awk '{print $5}' &gt; sweep3.txt
</code></pre>
<hr>
<p><strong>Done!</strong> This is everything I did for Activity 2.1.</p></body></html><!--EndFragment-->
</body>
</html>