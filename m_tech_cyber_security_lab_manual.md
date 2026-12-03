# LAB MANUAL – M.Tech Cyber Security (Module I: Networks & Security)

---

## LAB NO. 01 - Study of Basic Network Commands

### 1. Aim
To study and execute basic network and configuration commands: `ipconfig`, `ping`, `traceroute`/`tracert`, `pathping`, `nslookup`, and help commands using `/?` or `--help`.

### 2. Tools Used
* Windows $10/11$ or Linux OS
* Command Prompt / Terminal
* Internet Connection

### 3. Theory
* **`ipconfig`**: Displays network configuration (IP address, subnet mask, gateway).
* **`ping`**: Tests network connectivity using ICMP Echo Request/Reply.
* **`traceroute`/`tracert`**: Shows the path a packet takes to reach its destination.
* **`pathping`**: Combines `ping` + `traceroute` to show hop loss.
* **`nslookup`**: DNS lookup tool to find IP address of domain names.
* **`/?` or `--help`**: Provides help for any system command.

### 4. Procedure
1. Open Command Prompt (Windows) or Terminal (Linux).
2. Type `ipconfig` and note IP details.
3. Ping any public server: `ping google.com`.
4. Run traceroute:
   * **Windows:** `tracert google.com`
   * **Linux:** `traceroute google.com`
5. Run pathping: `pathping google.com`.
6. Perform DNS lookup: `nslookup google.com`.
7. Check help: `ping /?`, `ipconfig /?`.

### 5. Screenshots
*(Student will paste screenshots here)*

### 6. Observations
* Ping response time, packet loss
* Route hops
* DNS resolution details
* Network adapter IP configuration

### 7. Result
Basic network commands were executed successfully.

### 8. Conclusion
Students learned how to troubleshoot connectivity using standard network utilities.

---

## LAB NO. 02 - Adding and Managing User Profiles & Permissions
**Duration:** 2 Hours

### 1. Aim
To learn creation, modification, and management of user accounts and setting file/folder permissions.

### 2. Tools Used
* Windows/Linux OS
* Command Prompt / Terminal
* Administrative privileges

### 3. Theory
* **User Accounts:** Identify users, groups, and privileges.
* **Permissions:** Read, Write, Execute, Modify.
* **Linux** uses `chmod`, `chown`, `usermod`.
* **Windows** uses GUI + `net user`, `icacls`.

### 4. Procedure

#### Windows:
1. Open **Control Panel $\rightarrow$ User Accounts**.
2. Create a new local user.
3. Modify password and account type.
4. Right-click folder $\rightarrow$ **Properties $\rightarrow$ Security $\rightarrow$ Assign permissions**.

#### Linux:
1. Create user: `sudo adduser student1`
2. Add to group: `sudo usermod -aG sudo student1`
3. Change permissions: `chmod 755 folder`
4. Change owner: `chown student1:student1 folder`

### 5. Screenshots
*(Paste OS screenshots)*

### 6. Observations
* Users created successfully.
* Permissions changed as per requirement.

### 7. Result
User management operations were performed successfully.

### 8. Conclusion
Students understood user & permission management in operating systems.

---

## LAB NO. 03 - Wireless File Transfer (Laptop to Mobile)
**Duration:** 2 Hours

### 1. Aim
To transfer files wirelessly using Wi-Fi, Bluetooth, or hotspot sharing.

### 2. Tools Used
* Laptop
* Smartphone
* Wi-Fi / Bluetooth

### 3. Theory
Wireless communication uses radio waves to transfer data without cables. Bluetooth provides short-range transfer; Wi-Fi provides high-speed transfer.

### 4. Procedure
1. Turn on Wi-Fi/Bluetooth on both devices.
2. Pair devices (Bluetooth) OR connect to the same hotspot.
3. Transfer files using:
   * Bluetooth file transfer
   * Wi-Fi file sharing apps
   * Nearby Share (Windows/Android)

### 5. Screenshots
*(Students paste screenshots here)*

### 6. Observations
* Transfer speed & connectivity status.

### 7. Result
Wireless file transfer succeeded.

### 8. Conclusion
Understood wireless connectivity & file transfer technologies.

---

## LAB NO. 04 - DHCP Release & Renew
**Duration:** 2 Hours

### 1. Aim
To release and renew IP address using DHCP on a laptop.

### 2. Tools Used
* Windows/Linux OS
* DHCP-enabled Wi-Fi network

### 3. Theory
DHCP automatically assigns IP addresses.
* **Commands:**
  * `ipconfig /release`
  * `ipconfig /renew`

### 4. Procedure
1. Connect to Wi-Fi.
2. Open CMD as administrator.
3. Type:
   ```cmd
   ipconfig /release
   ipconfig /renew
   ```
4. Check new IP: `ipconfig`.

### 5. Observations
* Record old IP vs new IP.

### 6. Result
DHCP lease was successfully refreshed.

### 7. Conclusion
Student learned DHCP allocation process.

---

## LAB NO. 05 - Basics of Cisco Packet Tracer & Peer-to-Peer Network
**Duration:** 2 Hours

### 1. Aim
To understand the basics of Cisco Packet Tracer and create a simple peer-to-peer network between two PCs.

### 2. Tools Used
* Cisco Packet Tracer (7.x or 8.x)
* Laptop/PC

### 3. Theory
Cisco Packet Tracer is a network simulation tool that allows users to design, configure, visualize, and test networks.

A peer-to-peer (P2P) network connects two computers directly, allowing file sharing and communication without needing routers or switches.

* **Cables Used:**
  * **Copper Cross-Over Cable:** Used for PC-to-PC direct connections.
* **IP Address Example:**
  * **PC1:** `192.168.1.1` / `255.255.255.0`
  * **PC2:** `192.168.1.2` / `255.255.255.0`

### 4. Procedure
1. Open Cisco Packet Tracer.
2. From **End Devices**, drag `PC1` and `PC2` onto the workspace.
3. Select **Connections $\rightarrow$ Copper Cross-Over Cable**.
4. Connect `PC1` (`FastEthernet0`) to `PC2` (`FastEthernet0`).
5. Configure IP address of `PC1`:
   * **Desktop $\rightarrow$ IP Configuration $\rightarrow$** Enter `192.168.1.1` / `255.255.255.0`
6. Configure IP address of `PC2`:
   * **Desktop $\rightarrow$ IP Configuration $\rightarrow$** Enter `192.168.1.2` / `255.255.255.0`
7. Test connectivity:
   * **Desktop $\rightarrow$ Command Prompt $\rightarrow$** Type: `ping 192.168.1.2` (from PC1)

### 5. Screenshots
*(Students paste screenshots of topology, IP configuration, ping results)*

### 6. Observations
* Ping reply from PC2 observed successfully.
* Network connectivity created without switch/router.

### 7. Result
A peer-to-peer network was successfully created and tested.

### 8. Conclusion
Students learned basic Packet Tracer usage and direct PC communication.

---

## LAB NO. 06 - Hub Functioning & LAN Simulation Using Hub
**Duration:** 2 Hours

### 1. Aim
To understand the functioning of a hub and simulate a LAN using a hub in Cisco Packet Tracer.

### 2. Tools Used
* Cisco Packet Tracer
* PT-Hub
* PCs

### 3. Theory
A hub is a Layer-1 device that broadcasts incoming frames to all connected devices, causing collisions and low security. Hubs do **NOT** learn MAC addresses.

### 4. Procedure
1. Open Packet Tracer and place a Hub on workspace.
2. Add 3 PCs (`PC1`, `PC2`, `PC3`).
3. Use **Copper Straight-Through Cable** to connect:
   * `PC1` $\rightarrow$ Hub
   * `PC2` $\rightarrow$ Hub
   * `PC3` $\rightarrow$ Hub
4. Assign IP addresses:
   * `PC1`: `192.168.1.1`
   * `PC2`: `192.168.1.2`
   * `PC3`: `192.168.1.3`
5. From `PC1`, open **Command Prompt $\rightarrow$** `ping 192.168.1.2`
6. Try `PC1` $\rightarrow$ `PC3` ping.
7. Switch to **Simulation Mode** to observe packet broadcasting.

### 5. Screenshots
*(Topology, PC configs, simulation view)*

### 6. Observations
* Hub broadcasts all frames.
* Packet collisions visible in simulation mode.

### 7. Result
LAN using hub was configured and tested successfully.

### 8. Conclusion
Students understood broadcast behavior of hubs.

---

## LAB NO. 07 - Switch Functioning & LAN Simulation Using Switch
**Duration:** 2 Hours

### 1. Aim
To understand the functioning of a switch and simulate a LAN using the switch in Packet Tracer.

### 2. Tools Used
* Switch (2960)
* PCs
* Cisco Packet Tracer

### 3. Theory
A switch works at Layer-2 and forwards frames based on MAC address. It builds a MAC address table, reducing broadcasts.

### 4. Procedure
1. Add a Switch (`2960`).
2. Add 3 PCs and connect them using **Straight-Through Cables**.
3. Configure IP addresses on the same network:
   * `PC1`: `192.168.10.1`
   * `PC2`: `192.168.10.2`
   * `PC3`: `192.168.10.3`
4. Test connectivity using `ping` commands.
5. View MAC Table:
   * Click **Switch $\rightarrow$ CLI $\rightarrow$** `show mac-address-table`

### 5. Screenshots
*(Topology, PC configs, MAC table)*

### 6. Observations
* Switch stores MAC addresses.
* Unicast forwarding visible.

### 7. Result
LAN created successfully using a switch.

### 8. Conclusion
Students understood intelligent forwarding behavior of switches.

---

## LAB NO. 08 - Router Basics & Inter-LAN Communication

### 1. Aim
To understand routers and configure inter-LAN communication using Packet Tracer.

### 2. Tools Used
* Router (Generic/1841/2911)
* Switches
* PC
* Packet Tracer

### 3. Theory
Router works at Layer-3, forwarding packets between different networks/subnets. Router interfaces must belong to different networks.

### 4. Procedure
1. Create two LANs:
   * **LAN 1:** `192.168.1.0/24`
   * **LAN 2:** `192.168.2.0/24`
2. Add a Router with at least 2 Gigabit Ethernet ports.
3. Connect:
   * LAN1 Switch $\rightarrow$ Router `G0/0`
   * LAN2 Switch $\rightarrow$ Router `G0/1`
4. Assign IPs:
   * **Router `G0/0`:** `192.168.1.1`
   * **Router `G0/1`:** `192.168.2.1`
   * **`PC1`:** `192.168.1.10` $\rightarrow$ GW `192.168.1.1`
   * **`PC2`:** `192.168.2.10` $\rightarrow$ GW `192.168.2.1`
5. Enable interfaces:
   ```ios
   Router> enable
   Router# configure terminal
   Router(config)# interface g0/0
   Router(config-if)# no shutdown
   Router(config-if)# exit
   ```
   *(Note: Repeat `no shutdown` for interface `g0/1`)*
6. Ping across LANs:
   * `PC1` $\rightarrow$ `ping 192.168.2.10`

### 5. Screenshots
*(Topology, router config, ping)*

### 6. Observations
* Router successfully forwards packets between networks.

### 7. Result
Inter-LAN communication was achieved using a router.

### 8. Conclusion
Students learned routing fundamentals.

---

## LAB NO. 09 - Wireless LAN in Packet Tracer
**Duration:** 3 Hours

### 1. Aim
To construct a Wireless LAN and enable PC-to-PC wireless communication.

### 2. Tools Used
* Wireless Router
* Wireless PCs/Laptops
* Packet Tracer

### 3. Theory
Wireless networks use Wi-Fi standards (802.11) to provide communication without cables. Wireless router provides DHCP, SSID, and encryption.

### 4. Procedure
1. Add Wireless Router (`WRT300N`).
2. Add Wireless PCs (`Laptop-PT` with Wi-Fi NIC).
3. Configure Wireless Router:
   * **SSID:** `StudentLab`
   * **Security:** `WPA2-PSK`
   * **Password:** `12345678`
4. Connect PCs to Wi-Fi:
   * **Desktop $\rightarrow$ PC Wireless $\rightarrow$** Connect to `StudentLab`
5. Test connectivity:
   * `ping <other-PC-IP>`

### 5. Screenshots
*(Topology, Wi-Fi settings, ping results)*

### 6. Observations
* Devices connected wirelessly and communicated successfully.

### 7. Result
Wireless LAN created successfully.

### 8. Conclusion
Students learned Wi-Fi configuration in Packet Tracer.

---

## LAB NO. 10 - ARP Operation in Simple LAN
**Duration:** 2 Hours

### 1. Aim
To construct a simple LAN and understand the working of ARP using Packet Tracer.

### 2. Tools Used
* Switch
* PCs
* Packet Tracer

### 3. Theory
**ARP** = Address Resolution Protocol.
* Used to map **IP Address $\rightarrow$ MAC Address**.
* Stored in ARP Table using `arp -a`.

### 4. Procedure
1. Add Switch + 2 PCs.
2. Connect using **Straight-Through Cables**.
3. Assign IPs:
   * `PC1`: `192.168.5.1`
   * `PC2`: `192.168.5.2`
4. Ping `PC2` from `PC1`.
5. Check ARP table:
   * `PC1` $\rightarrow$ **Command Prompt $\rightarrow$** `arp -a`
   * Observe MAC entry of `PC2`.

### 5. Screenshots
*(Topology, arp table, ping)*

### 6. Observations
* MAC address of destination PC appears after first ping.

### 7. Result
ARP functionality verified successfully.

### 8. Conclusion
Students understood how ARP resolves addresses.

---

## LAB NO. 11 - Wireshark Packet Capture & Analysis
**Duration:** 4 Hours

### 1. Aim
To capture live network packets using Wireshark and analyze HTTP request/response behaviour, protocol types, IP addresses, and packet timing information.

### 2. Tools / Software Used
* Wireshark (latest version from [https://www.wireshark.org/](https://www.wireshark.org/))
* Laptop/PC with internet
* Web browser (Chrome/Firefox/Edge)

### 3. Theory
Wireshark is a network protocol analyzer used to inspect packets in real-time.

* **Key concepts:**
  * **Packet Capture:** Collecting packets from network interfaces.
  * **Protocol Analysis:** Identifying packet types (DNS, TCP, HTTP etc.)
  * **HTTP GET/OK:** The basic request/response of web communication.
  * **Timing Analysis:** Measuring latency between request and server reply.

* **Protocols commonly visible include:**
  * Ethernet II
  * ARP
  * DNS
  * TCP
  * UDP
  * HTTP/HTTPS
  * TLS
  * ICMP

### 4. Procedure
1. Open Wireshark.
2. Select your active network interface (Wi-Fi or Ethernet).
3. Click **Start Capture** (blue fin icon).
4. Open any website (e.g., `https://www.google.com`) in a browser.
5. Return to Wireshark and click **Stop Capture** (red square).
6. Apply or remove filters as needed to analyze packets.
7. Answer the assignment questions:
   * Identify protocols
   * Measure HTTP GET $\rightarrow$ HTTP OK timing
   * Find IP addresses
   * Print selected packets

### 5. Assignment Questions & Answers (Format for Students to Fill)

#### (a) List of protocols observed in packet-listing window
**Answer:**  
*(Students will list visible protocols such as:)*
* ARP
* DNS
* TCP
* UDP
* HTTP
* TLSv1.3
* ICMP
* DHCP
* etc.

#### (b) Time taken between HTTP GET and HTTP OK reply
**Steps to find:**
1. Find the `HTTP GET` packet.
2. Note the timestamp.
3. Find the corresponding `HTTP 200 OK` packet.
4. Note its timestamp.
5. Calculate:
   $$\text{Time Difference} = \text{Time}(\text{HTTP OK}) - \text{Time}(\text{HTTP GET})$$

**Answer:**  
Time taken: `_________` seconds

#### (c) What is the IP address of the website visited and the IP address of your computer?
**Steps:**
1. Select DNS response or HTTP packet from the site.
2. Check "Source" and "Destination" columns.

**Answer:**  
* **Website IP Address (Server):** `___________________`
* **Computer IP Address (Client):** `___________________`

#### (d) Print the two HTTP messages (GET & OK)
**Steps:**
1. Select the `HTTP GET` packet.
2. Go to **File $\rightarrow$ Print**.
3. Choose:
   * **Packet Range:** Selected Packet Only
   * **Format:** Print as displayed
4. Repeat for `HTTP OK` packet.
5. Attach both printed pages/screenshots below.

### 6. Screenshots / Printouts
*(Students must paste screenshots of:)*
* Packet capture
* Protocol list
* HTTP GET packet
* HTTP OK packet
* Time measurement
* Printed packet output

### 7. Observations
*Example:*
* Multiple protocols were visible (TCP, DNS, TLS).
* HTTP GET and HTTP OK exchange completed within `_____` seconds.
* Client IP and server IP correctly identified.

### 8. Result
Wireshark was successfully used to capture packets, analyze HTTP communication, identify protocols, and determine IP addresses and timing details.

### 9. Conclusion
Students gained hands-on experience in packet capturing, protocol analysis, and HTTP trace inspection using Wireshark.

---

## LAB NO. 12 - Subnetting Problems
**Duration:** 4 Hours

*Students will calculate subnet masks, number of hosts, and network ranges.*