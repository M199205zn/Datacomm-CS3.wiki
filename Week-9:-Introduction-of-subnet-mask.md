In **Cisco networking**, a **subnet mask** is a fundamental concept used to divide an IP address into a **network portion** and a **host portion**. It helps routers and devices determine whether an IP address is **within the same network** or **belongs to a different network**.  

---

## 🎯 **What is a Subnet Mask?**  
- A **subnet mask** is a 32-bit number that segments an IP address.  
- It uses **binary 1s** to represent the **network part** and **binary 0s** for the **host part**.  
- It is applied through a **bitwise AND operation** to determine the **network ID** of an IP address.

---

## 🔄 **How Does It Work in Cisco Devices?**

### **Example: IP Address and Subnet Mask**  
- **IP Address:** `192.168.1.10`  
- **Subnet Mask:** `255.255.255.0`  

**Binary Representation:**  
- IP Address:  
  `11000000.10101000.00000001.00001010`  
- Subnet Mask:  
  `11111111.11111111.11111111.00000000`  

**Applying Bitwise AND:**  
```
11000000.10101000.00000001.00001010 (IP Address)  
AND  
11111111.11111111.11111111.00000000 (Subnet Mask)  
=  
11000000.10101000.00000001.00000000 (Network Address: 192.168.1.0)
```

- The **network address** is **`192.168.1.0`**, which identifies the specific network.  
- The remaining bits (zeros) define the **host range** within that network.

---

## ✅ **Why is Subnet Mask Important in Cisco Networking?**  
1. **Network Identification:**  
   - Determines the **network portion** of an IP address.  
2. **Routing Decisions:**  
   - Cisco routers use the subnet mask to decide whether to route a packet **locally** or to a **remote network**.  
3. **Subnetting:**  
   - Helps in dividing a larger network into **smaller sub-networks** to improve security and reduce congestion.  

---

## ⚙️ **Subnet Mask in Cisco Router Configuration**  
Here's how you would configure a subnet mask on a Cisco router:  

```bash
Router> enable
Router# configure terminal
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# exit
Router# write memory
```

### **Explanation:**  
- `ip address 192.168.1.1 255.255.255.0` – Assigns the IP and subnet mask to the interface.  
- `no shutdown` – Activates the interface.  
- `write memory` – Saves the configuration.

---

![image](https://github.com/user-attachments/assets/ddded467-ee15-4c51-903d-ffe4aaec3d73)


## 🧮 **Subnetting Example in Cisco**  
Suppose you need **4 subnets** from the `192.168.1.0/24` network.

1. Borrow **2 bits** from the host portion → Subnet mask becomes `/26` or `255.255.255.192`.  
2. Subnet Ranges:  
   - Subnet 1: `192.168.1.0 - 192.168.1.63`  
   - Subnet 2: `192.168.1.64 - 192.168.1.127`  
   - Subnet 3: `192.168.1.128 - 192.168.1.191`  
   - Subnet 4: `192.168.1.192 - 192.168.1.255`

---

<html><head></head><body><p>Let's break down the subnetting process step by step for the <strong>192.168.1.0/24</strong> network.</p>
<hr>
<h3><strong>1. Original Network Information</strong></h3>
<ul>
<li><strong>Network Address</strong>: <code inline="">192.168.1.0</code></li>
<li><strong>CIDR Notation</strong>: <code inline="">/24</code></li>
<li><strong>Default Subnet Mask</strong>: <code inline="">255.255.255.0</code></li>
<li><strong>Total Hosts</strong>: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mn>2</mn><mn>8</mn></msup><mo>−</mo><mn>2</mn><mo>=</mo><mn>254</mn></mrow><annotation encoding="application/x-tex">2^8 - 2 = 254</annotation></semantics></math></span> (since 8 bits are available for hosts, and we subtract 2 for the network and broadcast addresses).</li>
</ul>
<hr>
<h3><strong>2. Requirement: Create 4 Subnets</strong></h3>
<ul>
<li>To divide the network into <strong>4 subnets</strong>, you need to <strong>borrow bits</strong> from the host portion.</li>
<li><strong>Formula to determine bits to borrow</strong>:
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msup><mn>2</mn><mi>n</mi></msup><mo>≥</mo><mtext>number&nbsp;of&nbsp;required&nbsp;subnets</mtext></mrow><annotation encoding="application/x-tex">2^n \geq \text{number of required subnets}</annotation></semantics></math></span>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msup><mn>2</mn><mn>2</mn></msup><mo>=</mo><mn>4</mn></mrow><annotation encoding="application/x-tex">2^2 = 4</annotation></semantics></math></span>
</li>
<li>So, <strong>2 bits</strong> need to be borrowed from the host portion.</li>
</ul>
<hr>
<h3><strong>3. New Subnet Mask</strong></h3>
<ul>
<li>Original subnet mask: <code inline="">/24</code> → <strong><code inline="">255.255.255.0</code></strong></li>
<li>Borrowing 2 bits adds to the subnet portion, so the new CIDR is:
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>24</mn><mo>+</mo><mn>2</mn><mo>=</mo><mn>26</mn></mrow><annotation encoding="application/x-tex">24 + 2 = 26</annotation></semantics></math></span>
</li>
<li>New subnet mask: <strong><code inline="">/26</code></strong> → <strong><code inline="">255.255.255.192</code></strong>
<ul>
<li>Why 192? In binary, the last octet looks like this:
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>11000000</mn><mo>=</mo><mn>192</mn></mrow><annotation encoding="application/x-tex">11000000 = 192</annotation></semantics></math></span>
The first two bits are for the subnet, and the remaining six are for the hosts.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>4. Calculating Subnet Ranges</strong></h3>
<ul>
<li><strong>Block size</strong> is determined by:
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>256</mn><mo>−</mo><mn>192</mn><mo>=</mo><mn>64</mn></mrow><annotation encoding="application/x-tex">256 - 192 = 64</annotation></semantics></math></span>
</li>
<li>This means each subnet will increment by 64 in the last octet.</li>
</ul>
<hr>
<h3><strong>Subnet Breakdown</strong></h3>

Subnet | Network Address | First Host | Last Host | Broadcast Address
-- | -- | -- | -- | --
1 | 192.168.1.0 | 192.168.1.1 | 192.168.1.62 | 192.168.1.63
2 | 192.168.1.64 | 192.168.1.65 | 192.168.1.126 | 192.168.1.127
3 | 192.168.1.128 | 192.168.1.129 | 192.168.1.190 | 192.168.1.191
4 | 192.168.1.192 | 192.168.1.193 | 192.168.1.254 | 192.168.1.255


<hr>
<h3><strong>5. How Many Hosts Per Subnet?</strong></h3>
<ul>
<li>Remaining host bits: <strong>6 bits</strong> (since we borrowed 2 out of 8).</li>
<li>Number of hosts per subnet:
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msup><mn>2</mn><mn>6</mn></msup><mo>−</mo><mn>2</mn><mo>=</mo><mn>62</mn><mtext>&nbsp;usable&nbsp;hosts</mtext></mrow><annotation encoding="application/x-tex">2^6 - 2 = 62 \text{ usable hosts}</annotation></semantics></math></span>
(Subtract 2 for the network and broadcast addresses.)</li>
</ul>
<hr>
<h3>✅ <strong>Key Points to Remember</strong>:</h3>
<ul>
<li>Borrowing <strong>2 bits</strong> gives you <strong>4 subnets</strong>.</li>
<li>Each subnet supports <strong>62 usable hosts</strong>.</li>
<li>The increment in each subnet is <strong>64</strong>, based on the block size.</li>
<li>The subnet mask <strong><code inline="">255.255.255.192</code></strong> reflects the 2 borrowed bits.</li>
</ul>


---

## 🚀 **Key Points to Remember**  
- Subnet masks are essential for **efficient IP addressing** and **routing decisions**.  
- Cisco devices use subnet masks to differentiate between **network and host** portions.  
- Proper subnetting enhances **network performance** and **security**.

In Cisco networking, mastering subnet masks is crucial for efficient network design and troubleshooting!

---

<html><head></head><body><p>In <strong>networking</strong>, an <strong>IP address</strong> consists of two main parts: the <strong>network part</strong> and the <strong>host part</strong>. These parts are determined by the <strong>subnet mask</strong>. Understanding these concepts is essential for subnetting, routing, and overall network design.</p>
<hr>
<h2>🎯 <strong>1. Network Part</strong></h2>
<ul>
<li>The <strong>network part</strong> of an IP address identifies the <strong>specific network</strong> to which the device (host) belongs.</li>
<li>It is defined by the <strong>binary 1s</strong> in the subnet mask.</li>
<li>All devices within the same network share the <strong>same network part</strong> of their IP addresses.</li>
<li>Routers use this part to determine how to route packets.</li>
</ul>
<hr>
<h2>📡 <strong>2. Host Part</strong></h2>
<ul>
<li>The <strong>host part</strong> identifies the <strong>individual device</strong> (like a computer, printer, or router) within a network.</li>
<li>It is defined by the <strong>binary 0s</strong> in the subnet mask.</li>
<li>This part must be <strong>unique</strong> for each device within the same network to avoid IP conflicts.</li>
</ul>
<hr>
<h2>🔄 <strong>Example: IP Address Breakdown</strong></h2>
<p>Given the following:</p>
<ul>
<li><strong>IP Address:</strong> <code inline="">192.168.1.10</code></li>
<li><strong>Subnet Mask:</strong> <code inline="">255.255.255.0</code> (or <code inline="">/24</code>)</li>
</ul>
<h3><strong>Binary Representation</strong></h3>

Type | 1st Octet | 2nd Octet | 3rd Octet | 4th Octet
-- | -- | -- | -- | --
IP Address | 11000000 | 10101000 | 00000001 | 00001010
Subnet Mask | 11111111 | 11111111 | 11111111 | 00000000


<ul>
<li><strong>Network Part:</strong> First <strong>26 bits</strong> → <code inline="">192.168.1.128</code></li>
<li><strong>Host Part:</strong> Last <strong>6 bits</strong> → <code inline="">.2</code></li>
</ul>
<hr>
<h3><strong>Subnet Calculation</strong></h3>
<ul>
<li><strong>Network Address:</strong> <code inline="">192.168.1.128</code></li>
<li><strong>First Usable Host:</strong> <code inline="">192.168.1.129</code></li>
<li><strong>Last Usable Host:</strong> <code inline="">192.168.1.190</code></li>
<li><strong>Broadcast Address:</strong> <code inline="">192.168.1.191</code></li>
</ul>
<hr>
<h2>✅ <strong>Key Points to Remember</strong></h2>
<ol>
<li>The <strong>network part</strong> is determined by the <strong>1s</strong> in the subnet mask.</li>
<li>The <strong>host part</strong> is determined by the <strong>0s</strong> in the subnet mask.</li>
<li>Devices on the <strong>same network part</strong> can communicate without a router.</li>
<li>The <strong>host part</strong> must be unique within the network.</li>
</ol>
<p>This distinction helps routers determine how to deliver packets efficiently across networks. 🚀</p></body></html>

---

<html><head></head><body><p>Here's an example of how a <strong>bitwise AND operation</strong> is used to determine the <strong>Network ID</strong> of an IP address.</p>
<hr>
<h2>🎯 <strong>Given:</strong></h2>
<ul>
<li><strong>IP Address:</strong> <code inline="">192.168.10.15</code></li>
<li><strong>Subnet Mask:</strong> <code inline="">255.255.255.0</code></li>
</ul>
<hr>
<h2>🔄 <strong>Step 1: Convert to Binary</strong></h2>

Type | Decimal | Binary
-- | -- | --
IP Address | 192.168.10.15 | 11000000.10101000.00001010.00001111
Subnet Mask | 255.255.255.0 | 11111111.11111111.11111111.00000000


<hr>
<h2>⚙️ <strong>Step 2: Apply Bitwise AND Operation</strong></h2>
<p>The <strong>AND</strong> operation compares each bit:</p>
<ul>
<li>If <strong>both bits</strong> are <code inline="">1</code>, the result is <code inline="">1</code>.</li>
<li>If <strong>either bit</strong> is <code inline="">0</code>, the result is <code inline="">0</code>.</li>
</ul>
<pre><code>IP Address:    11000000.10101000.00001010.00001111  
Subnet Mask:   11111111.11111111.11111111.00000000  
-------------------------------------------------  
Network ID:    11000000.10101000.00001010.00000000  
</code></pre>
<hr>
<h2>🧮 <strong>Step 3: Convert Back to Decimal</strong></h2>
<ul>
<li><code inline="">11000000</code> → <code inline="">192</code></li>
<li><code inline="">10101000</code> → <code inline="">168</code></li>
<li><code inline="">00001010</code> → <code inline="">10</code></li>
<li><code inline="">00000000</code> → <code inline="">0</code></li>
</ul>
<p>✅ <strong>Network ID = <code inline="">192.168.10.0</code></strong></p>
<hr>
<h2>🚀 <strong>Summary</strong></h2>
<ul>
<li>The <strong>bitwise AND</strong> operation resulted in the <strong>Network ID</strong> <code inline="">192.168.10.0</code>.</li>
<li>This means the IP <code inline="">192.168.10.15</code> belongs to the network <code inline="">192.168.10.0</code>.</li>
<li>All devices within this network will have IPs ranging from <code inline="">192.168.10.1</code> to <code inline="">192.168.10.254</code>, with <code inline="">192.168.10.255</code> reserved for the <strong>broadcast address</strong>.</li>
</ul>
<p>This is how Cisco devices (and networks in general) determine if devices are within the same network!</p></body></html>