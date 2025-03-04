### **Hands-on Activity: Basic MikroTik Router Configuration on Windows**  

This activity will guide students through configuring a **MikroTik router** using **WinBox** on a **Windows PC**.  

---

## **Title:** Basic MikroTik Router Configuration on Windows  

### **Objective:**  
By the end of this activity, students should be able to:  
✅ Connect a **Windows PC** to a MikroTik router using **WinBox**  
✅ Assign **IP addresses** and configure a **DHCP Server**  
✅ Set up **NAT (Network Address Translation)** to enable internet sharing  
✅ Verify **network connectivity** using Windows tools  

---

## **Materials Needed:**  
- **MikroTik Router** (e.g., RB750, hAP Lite, or any RouterOS device)  
- **Ethernet cables**  
- **Windows PC/Laptop with WinBox installed**  
- **Internet connection (ISP modem or another router)**  

---

## **Activity Steps:**

### **Step 1: Connect to MikroTik Using Windows and WinBox**
1. **Connect your PC to MikroTik Router:**  
   - **Ether1 (WAN):** Connect to ISP Modem/Router  
   - **Ether2 (LAN):** Connect to your PC via an Ethernet cable  
   
2. **Set Your PC’s IP Address (If Needed):**  
   - Open **Control Panel → Network and Sharing Center → Change Adapter Settings**  
   - Right-click **Ethernet → Properties**  
   - Select **Internet Protocol Version 4 (TCP/IPv4) → Properties**  
   - Set **IP Address** manually: `192.168.88.10` / **Subnet Mask:** `255.255.255.0`  
   - Click **OK**  

3. **Open WinBox (Run as Administrator)**
   - Click **Neighbors** → Select **MikroTik MAC Address** → Click **Connect**  
   - Login with:  
     - **Username:** `admin`  
     - **Password:** *(leave blank, default setting)*  

---

### **Step 2: Configure WAN (Internet Connection)**
1. **Go to IP → DHCP Client**  
2. Click **Add (+)**  
3. Select **Ether1** (WAN)  
4. Check **Add Default Route**  
5. Click **OK**  
6. Verify that MikroTik receives an **IP address** from the ISP  

---

### **Step 3: Configure LAN and DHCP Server**
1. **Go to IP → Addresses → Add (+)**  
2. Set **Address:** `192.168.88.1/24`  
3. Select **Interface:** `Ether2` (LAN) → Click **OK**  

4. **Enable DHCP Server** for LAN:  
   - Go to **IP → DHCP Server → DHCP Setup**  
   - Select **Ether2** and follow the setup:  
     - **Network:** `192.168.88.0/24`  
     - **Gateway:** `192.168.88.1`  
     - **IP Range:** `192.168.88.2 - 192.168.88.254`  
     - **DNS Server:** `8.8.8.8`  
   - Click **OK**  

---

### **Step 4: Configure NAT (Internet Sharing)**
1. **Go to IP → Firewall → NAT**  
2. Click **Add (+)**  
3. Set **Chain:** `srcnat`  
4. Set **Out Interface:** `ether1` (WAN)  
5. Set **Action:** `masquerade`  
6. Click **OK**  

---

### **Step 5: Verify Connectivity on Windows**
1. **Set Your PC to Use DHCP**  
   - Go to **Network and Sharing Center → Change Adapter Settings**  
   - Right-click **Ethernet → Properties**  
   - Select **Internet Protocol Version 4 (TCP/IPv4) → Properties**  
   - Set **Obtain an IP Address Automatically**  
   - Click **OK**  

2. **Check Network Connection (CMD Test on Windows)**  
   - Open **Command Prompt** (`Win + R → type cmd → Enter`)  
   - Type: `ipconfig /all` and verify **IP address** (should be in `192.168.88.x` range)  
   - Test Internet:
     - `ping 192.168.88.1` (MikroTik gateway)  
     - `ping 8.8.8.8` (Google DNS)  
     - `ping google.com` (Check DNS resolution)  

---

### **Assessment Questions:**  
1. What is the purpose of configuring a **DHCP Server** on the LAN?  
2. How does the **NAT masquerade rule** help with internet sharing?  
3. How do you verify if a Windows PC has received an **IP address from MikroTik**?  

---

### **Expected Outcome:**  
✅ **MikroTik Router** should provide **internet access** to connected Windows PCs.  
✅ **Windows PC should receive an IP** via **DHCP** and successfully **ping external sites**.  
✅ Students should understand **basic MikroTik networking** concepts.  

