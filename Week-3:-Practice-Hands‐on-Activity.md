<h2><strong>💻 Hands-On Activity: Ethernet Network Setup &amp; Testing</strong></h2>
<h3><strong>🛠 Materials Needed:</strong></h3>
<ul>
<li>2-3 computers or laptops with Ethernet ports.</li>
<li>Ethernet cables (Cat5e or Cat6).</li>
<li>Network switch or router.</li>
<li>Network testing software (e.g., <strong>Ping, ipconfig, Wireshark</strong>).</li>
</ul>
<hr>
<h3><strong>👨‍💻 Step 1: Connecting a Wired Ethernet Network</strong></h3>
<ol>
<li><strong>Setup the network:</strong>
<ul>
<li>Connect computers to a switch using Ethernet cables.</li>
<li>Ensure the switch is powered on and connected to the router (if needed).</li>
</ul>
</li>
<li><strong>Check network configuration:</strong>
<ul>
<li>Open the terminal (Windows: <code inline="">cmd</code>, macOS/Linux: <code inline="">terminal</code>).</li>
<li>Type <code inline="">ipconfig</code> (Windows) or <code inline="">ifconfig</code> (Linux/macOS) to check the assigned IP addresses.</li>
</ul>
</li>
<li><strong>Test network connectivity:</strong>
<ul>
<li>Use the <code inline="">ping</code> command:
<pre><code>ping &lt;another computer's IP&gt;
</code></pre>
</li>
<li>If the connection is successful, you will see reply messages.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>👨‍💻 Step 2: Ethernet Speed Testing</strong></h3>
<ol>
<li><strong>Verify connection speed:</strong>
<ul>
<li>On Windows: Go to <strong>Control Panel → Network and Sharing Center → Ethernet Status</strong> to check the speed.</li>
<li>On macOS/Linux: Use the command:
<pre><code>ethtool eth0
</code></pre>
</li>
</ul>
</li>
<li><strong>Test data transfer speed:</strong>
<ul>
<li>Share a file over the network and measure transfer speed.</li>
<li>Use <strong>iPerf</strong> to test bandwidth:
<pre><code>iperf -c &lt;destination IP&gt;
</code></pre>
</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>👨‍💻 Step 3: Packet Analysis with Wireshark</strong></h3>
<ol>
<li>Install Wireshark on one computer.</li>
<li>Start capturing network traffic.</li>
<li>Observe Ethernet frames, MAC addresses, and packet flow.</li>
<li>Identify different protocols running on Ethernet (e.g., TCP, UDP).</li>
</ol>
<hr>

<h2><strong>🔚 Conclusion</strong></h2>
<ul>
<li>Ethernet is the backbone of modern LANs.</li>
<li>Different Ethernet standards provide varying speeds for different applications.</li>
<li>Hands-on practice helps in understanding Ethernet performance and troubleshooting.</li>
</ul>
<hr>
