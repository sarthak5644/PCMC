# MBA101 Networks & Security Lab: Step-by-Step Guide (Practicals 1–12)

M.Tech Cyber Security, Semester 1. A beginner-friendly walkthrough for performing every practical in your lab manuals.

## Before you start: setup and habits

**What you need installed**

- Windows 10/11 laptop (Linux/Ubuntu is optional for Practicals 1, 2 and 4).
- **Cisco Packet Tracer** (Practicals 5–10). It is free: create a Cisco Networking Academy account (NetAcad, "Packet Tracer" course or Skills for All), download the installer, install it and sign in.
- **Wireshark** (Practical 11) from wireshark.org. Keep the default options and let it install **Npcap** when asked.
- A smartphone and a Wi-Fi network or mobile hotspot (Practical 3).

**Good lab habits**

- Take a screenshot after every important step. Your manual has "Figure" slots for these.
- Record what you actually see in the Observations table. Your values (IP, MAC, time) will differ from the sample ones, and that is correct.
- In Packet Tracer, save often (Ctrl+S) with names like `Lab05_P2P.pkt`.
- To open **Command Prompt as Administrator** on Windows: press the Windows key, type `cmd`, right-click *Command Prompt*, choose *Run as administrator*.

---

## Practical 1: Basic network and configuration commands

**Goal:** Learn `ipconfig`, `ping`, `tracert`, `pathping`, `nslookup` and the help switch.

**Steps (Windows)**

1. Open Command Prompt.
2. See your network settings:

```
ipconfig
ipconfig /all
```

Note the IPv4 address, subnet mask, default gateway, DNS servers and MAC ("Physical Address"). `/all` gives the full detail.

3. Test reachability. Four replies mean the host is reachable:

```
ping google.com
```

Note Sent/Received/Lost and the Min/Max/Average time.

4. Trace the route, hop by hop:

```
tracert google.com
```

Each line is one router. `* * *` means that hop did not answer (often a firewall, not a fault).

5. Measure loss per hop (this takes about 25 seconds per run, so wait for it to finish):

```
pathping google.com
```

6. Resolve a name to IP addresses:

```
nslookup google.com
```

7. See the built-in help:

```
ping /?
ipconfig /?
```

**On Linux the equivalents are:** `ip addr` (or `ifconfig`), `ping -c 4 google.com`, `traceroute google.com`, `mtr google.com` (like pathping), `nslookup google.com`, `ping --help`.

**Screenshots to take:** help output, ping/pathping/nslookup, `ipconfig /all`.

**What to write in Observations:** your host name, adapter IPs, ping loss and average time, the hops from pathping, and the IPs nslookup returned.

---

## Practical 2: User profiles and OS permissions

**Goal:** Create a user, check group membership and set file permissions on Windows and Linux.

### Part A: Windows (Command Prompt as Administrator)

1. Create the user:

```
net user student1 LabPass@123 /add
```

Expect "The command completed successfully."

2. Check the account and its groups:

```
net user student1
```

3. Try adding it to the Users group:

```
net localgroup Users student1 /add
```

You will probably see *System error 1378*. That is normal: new users are already members of Users.

4. To make a user an administrator (optional): `net localgroup Administrators student1 /add`.
5. Set folder permissions: make a folder `C:\LabDir`, right-click → *Properties → Security → Edit → Add* `student1`, and tick Read or Write. Or use the command line:

```
mkdir C:\LabDir
icacls C:\LabDir /grant student1:(R)
icacls C:\LabDir
```

`(R)` is read, `(M)` modify, `(F)` full control.

6. Clean up after the lab: `net user student1 /delete`.

### Part B: Linux (Ubuntu terminal)

1. Create the user (it asks for a password and details):

```
sudo adduser student1
```

2. Add the user to the sudo group and check:

```
sudo usermod -aG sudo student1
id student1
```

3. Create a directory, set permissions and ownership:

```
mkdir /tmp/lab_dir
chmod 755 /tmp/lab_dir
sudo chown student1:student1 /tmp/lab_dir
ls -ld /tmp/lab_dir
```

**Understanding 755:** r=4, w=2, x=1. So 7 = rwx (owner), 5 = r-x (group), 5 = r-x (others). The `ls -ld` line shows `drwxr-xr-x student1 student1`.

4. Test access: `sudo -u student1 touch /tmp/lab_dir/a.txt` works. Create another user and try writing to the directory; it is denied, which proves the permissions work.
5. Clean up: `sudo deluser student1`.

**Screenshot:** the user creation and the group check.

---

## Practical 3: Wireless file transfer (laptop and mobile)

**Goal:** Send a file by Bluetooth and by Wi-Fi, and compare speed.

**Important:** Windows cannot send files by Bluetooth to an **iPhone** (iOS does not support the Bluetooth file-transfer profile). If you have an Android phone, use it for Method 1. With an iPhone, do Method 2 only and explain this limit in your observations.

**Step 1: Turn on Wi-Fi and Bluetooth** on both devices.

**Method 1: Bluetooth (Android)**

1. Laptop: *Settings → Bluetooth & devices → Add device → Bluetooth*, pick the phone.
2. Confirm the same passkey on both screens to pair.
3. Press Win+R, type `fsquirt`, press Enter (or right-click the Bluetooth tray icon → *Send a file*).
4. Choose the phone, browse to a test file, send, and accept on the phone.
5. Note the speed (usually a few hundred KB/s) and range (about 10 m).

**Method 2: Wi-Fi / hotspot**

1. Connect the laptop and phone to the same Wi-Fi or hotspot.
2. Easy options: Android *Quick Share* (with the Windows app), or *Phone Link*.
3. Universal option that works with iPhone too: on the laptop, in the folder with your file, run:

```
python -m http.server 8000
```

Find the laptop's IPv4 with `ipconfig`, then on the phone browser open `http://<laptop-IP>:8000` and download the file. Press Ctrl+C on the laptop to stop.

4. Use a file of about 50 MB, time it, and calculate speed = size ÷ time.

**Observations:** Wi-Fi is typically much faster (tens of MB/s) than Bluetooth (about 0.2 MB/s). Bluetooth needs pairing and has short range; Wi-Fi is encrypted by WPA2/WPA3.

---

## Practical 4: DHCP release and renew

**Goal:** Give up your IP lease and get a new one.

1. Connect the laptop to a router or hotspot that has DHCP (normal home Wi-Fi does). Open Command Prompt as Administrator.
2. Record the starting state:

```
ipconfig /all
```

Note the adapter's IPv4 address, subnet mask, *DHCP Server*, *Lease Obtained* and *Lease Expires*.

3. Release the lease. Your internet will drop for a moment:

```
ipconfig /release
```

The IPv4 address becomes blank or 169.254.x.x.

4. Request a new one:

```
ipconfig /renew
```

5. Verify with `ipconfig /all` and compare.

**Tips**

- Run the commands on your real Wi-Fi/Ethernet adapter. A VirtualBox Host-Only adapter (192.168.56.1) has a static address, so its IP will not change, and a "Media disconnected" adapter is skipped. To target one adapter: `ipconfig /release "Wi-Fi"` then `ipconfig /renew "Wi-Fi"`.
- The router often gives you the same address back. That is normal because it remembers the lease.
- Linux: `sudo dhclient -r` (release) then `sudo dhclient` (renew).

**Theory to remember (DORA):** Discover, Offer, Request, Acknowledge.

---

## Practical 5: Packet Tracer basics and peer-to-peer network

**Goal:** Connect two PCs directly and ping.

1. Open Packet Tracer. The bottom-left panel holds device categories; the big middle area is the workspace.
2. Click **End Devices** and drag two **PC** icons to the workspace (PC0, PC1).
3. Click **Connections** (lightning bolt icon) and select the **Copper Cross-Over** cable (dashed line).
4. Click PC0 and choose **FastEthernet0**, then click PC1 and choose **FastEthernet0**.
5. Wait for the link lights to turn **green**.
6. Configure PC0: click PC0 → **Desktop** tab → **IP Configuration** → select **Static** and enter IPv4 `192.168.1.1`, Subnet Mask `255.255.255.0`. Close the window.
7. Configure PC1 the same way with `192.168.1.2`, mask `255.255.255.0`.
8. Test: PC0 → Desktop → **Command Prompt**:

```
ping 192.168.1.2
```

Expected: 4 replies, 0% loss, TTL=128.

**Why cross-over?** Two same-type devices (PC to PC) need the transmit and receive pairs swapped. Packet Tracer shows a red link if the wrong cable is used.

**Packet Tracer modes:** *Realtime* runs normally; *Simulation* (bottom-right) lets you step through packets. You will use it in Practicals 6, 7 and 10.

---

## Practical 6: Hub and LAN simulation

**Goal:** See that a hub floods every frame to all ports.

1. Place a **Hub (Hub-PT)** from *Network Devices → Hubs*, and three PCs.
2. Use **Copper Straight-Through** cables from each PC's FastEthernet0 to a hub port.
3. Set static IPs: PC0 `192.168.1.1`, PC1 `192.168.1.2`, PC2 `192.168.1.3`, all mask `255.255.255.0`.
4. Click **Simulation** (bottom-right). In the event panel use *Edit Filters → Show All/None* and tick only **ICMP** (and ARP) to keep things clean.
5. Click the **Add Simple PDU** tool (closed-envelope icon) and click PC0 then PC1.
6. Press **Capture / Forward** repeatedly and watch the envelope. The hub copies the frame to **both** PC1 and PC2.
7. Observe: PC1 accepts it (green tick); PC2 discards it (red X) because the destination MAC is not its own.
8. Take a screenshot at the moment the hub is sending to both PCs.

**Key point for security:** On a hub every host receives every frame, so anyone can sniff traffic. This is why hubs are obsolete.

---

## Practical 7: Switch and LAN simulation

**Goal:** See MAC learning and selective forwarding.

1. Place a **2960 switch** (*Network Devices → Switches*) and three PCs.
2. Connect PCs to ports **Fa0/1, Fa0/2, Fa0/3** with straight-through cables. Wait for the link lights to go green (the switch needs about 30 seconds).
3. Set IPs: `192.168.10.1`, `.2`, `.3`, all mask `255.255.255.0`.
4. Click the switch → **CLI** tab, press Enter, then:

```
Switch> enable
Switch# show mac-address-table
```

It is empty at first (apart from system entries).

5. Ping from PC0 to PC1 and PC2 (`ping 192.168.10.2`), then run `show mac-address-table` again. You should now see three **DYNAMIC** entries in VLAN 1 with MAC addresses mapped to Fa0/1, Fa0/2 and Fa0/3.
6. Simulation test: send a Simple PDU from PC0 to PC1. The switch forwards only to PC1, and PC2 gets nothing (unlike the hub).
7. Screenshot the topology and the MAC table.

**Hub vs switch:** hub = Layer 1, one collision domain, floods; switch = Layer 2, a collision domain per port, forwards by MAC.

---

## Practical 8: Router basics and inter-LAN communication

**Goal:** Connect two different subnets through a router.

**Topology:** PC0 → Switch0 → Router0 G0/0, and PC1 → Switch1 → Router0 G0/1.

1. Place Router **1941**, two **2960** switches, two PCs. Cable PC0 to Switch0 (Fa0/1) and Switch0 (Fa0/2) to Router G0/0. Cable PC1 to Switch1 (Fa0/1) and Switch1 (Fa0/2) to Router G0/1, all with straight-through cables.
2. Configure PC0: IP `192.168.1.10`, mask `255.255.255.0`, **Default Gateway `192.168.1.1`**.
3. Configure PC1: IP `192.168.2.10`, mask `255.255.255.0`, **Default Gateway `192.168.2.1`**.
4. Click Router0 → **CLI** (answer `no` to the initial configuration dialog, then press Enter) and type:

```
Router> enable
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# interface gigabitEthernet 0/1
Router(config-if)# ip address 192.168.2.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# end
Router# show ip route
```

5. The routing table should show two **C** (connected) routes: 192.168.1.0/24 and 192.168.2.0/24. If the links are red, `no shutdown` was missed.
6. From PC0 Command Prompt: `ping 192.168.2.10`. The first ping may time out while ARP resolves, then you get replies.
7. Save the router config with `copy running-config startup-config` (optional).

**Why the gateway matters:** a PC sends any off-subnet traffic to its default gateway, which is the router's interface on its own LAN.

---

## Practical 9: Wireless LAN in Packet Tracer

**Goal:** Build an encrypted Wi-Fi network.

1. Place a **Wireless Router WRT300N** (*Network Devices → Wireless Devices*) and two **Laptops** (*End Devices*).
2. Install the wireless card on each laptop: click it → **Physical** tab → switch **off** the power button → drag the wired module out of its slot → drag **WPC300N** into the empty slot → switch power **on**.
3. Configure the router: click it → **GUI** tab → **Wireless → Basic Wireless Settings**. Set SSID to `StudentLab` and click *Save Settings*.
4. Go to **Wireless Security**: Security Mode **WPA2 Personal**, Encryption **AES**, Passphrase `Password123`, then *Save Settings*.
5. On each laptop: **Desktop → PC Wireless**, open **Connect** tab, click **Refresh**, select `StudentLab`, click **Connect**, enter the passphrase.
6. Verify DHCP: laptop → Desktop → Command Prompt → `ipconfig`. The IP is normally in `192.168.0.100` onward with gateway `192.168.0.1`.
7. Ping the other laptop's IP. Replies mean the WLAN works.

**Theory points:** the router is acting as an access point, DHCP server and gateway. WPA2-PSK uses AES-CCMP encryption.

---

## Practical 10: ARP in a simple LAN

**Goal:** Watch ARP broadcast request and unicast reply.

1. Build the same switch LAN as Practical 7, but use network `192.168.5.0/24` (PC0 `192.168.5.1`, PC1 `192.168.5.2`, PC2 `192.168.5.3`, mask `255.255.255.0`).
2. PC0 → Desktop → Command Prompt:

```
arp -a
```

It shows no entries. (If it has entries, clear with `arp -d`.)

3. Switch to **Simulation** mode, set the filter to **ARP** and **ICMP**, and add a Simple PDU from PC0 to PC1.
4. Step with **Capture / Forward**:
   - PC0 broadcasts an **ARP Request** (destination `FFFF.FFFF.FFFF`); the switch floods it.
   - PC1 sends a **unicast ARP Reply** with its MAC.
   - Then the ICMP echo travels normally.
5. Click an envelope to open the PDU details and look at the MAC fields. Take a screenshot of the ARP request.
6. Return to Realtime and run `arp -a` on PC0 again. It now lists `192.168.5.2` with a dynamic MAC.

---

## Practical 11: Wireshark capture and HTTP analysis

**Goal:** Capture web traffic and answer questions (a) to (d).

1. Install and start Wireshark. On the welcome screen, select your active adapter (the one with the moving activity graph, usually Wi-Fi).
2. Click the blue **shark fin** to start capture.
3. In a browser open `http://example.com` (plain HTTP, so it shows up readable) and then `www.google.com`. Note that most sites like Google use HTTPS, which Wireshark shows as TLS/QUIC and not as HTTP.
4. Click the red **square** to stop.
5. Set time format: **View → Time Display Format → Seconds Since Beginning of Capture**.

**(a) Protocols observed:** Look at the **Protocol** column in the unfiltered capture and list the distinct names (for example DNS, TCP, TLSv1.3, QUIC, UDP, HTTP, ARP, ICMP). You can also use *Statistics → Protocol Hierarchy*.

**(b) GET to 200 OK time:**

1. Type `http` in the display-filter bar and press Enter.
2. Find the packet with `GET / HTTP/1.1` and note its **Time**.
3. Find the reply `HTTP/1.1 200 OK` and note its Time.
4. Latency = Time(200 OK) − Time(GET). As a cross-check, open the 200 OK packet and expand *Hypertext Transfer Protocol*, where the **Time since request** field shows the same value.

Useful filters: `http.request.method == "GET"` and `http.response.code == 200`.

**(c) Client and server IPs:** In the GET packet, **Source** is your local client IP (matches `ipconfig`) and **Destination** is the website's server IP. In the 200 OK packet they are reversed.

**(d) Print the packets:** Click the GET packet → **File → Print**, choose **Selected packet only** (and *Packet details: As displayed*), and print to PDF. Repeat for the 200 OK packet.

**Fill your own values** into the blanks in the manual's Observations table: packet numbers, the time difference, and both IP addresses. Do not copy sample values.

**If no HTTP shows up:** the browser may have forced HTTPS. Try `http://neverssl.com` and type `http://` explicitly.

---

## Practical 12: VLSM design

**Goal:** Split a parent network into subnets of different sizes without waste or overlap.

**Method (follow it every time)**

1. **Sort** the host requirements from largest to smallest.
2. For each requirement H, find the smallest h with 2^h − 2 ≥ H. The prefix is **/(32 − h)** and the block size is 2^h.
3. Allocate the largest subnet first at the start of the parent block, then place the next one right after it, and so on. Each subnet must start at a multiple of its own block size.
4. For each subnet write: network address, prefix, first/last usable host, broadcast.

**Quick reference of host bits:** 2 hosts → /30, 6 → /29, 14 → /28, 30 → /27, 62 → /26, 126 → /25, 254 → /24, 510 → /23, 1022 → /22, 2046 → /21.

**Worked example (a): 192.168.1.0/24 with 100, 25 and 6 hosts**

- 100 hosts → h=7 (126 usable) → **/25**, block size 128 → 192.168.1.0/25 (range .0–.127, usable .1–.126, broadcast .127).
- 25 hosts → h=5 (30 usable) → **/27**, block 32 → 192.168.1.128/27 (usable .129–.158, broadcast .159).
- 6 hosts → h=3 (6 usable) → **/29**, block 8 → 192.168.1.160/29 (usable .161–.166, broadcast .167).

Alternative combinations come from placing the same-size blocks at other aligned positions (for example the /25 in the upper half, with the smaller ones in the lower half), as your manual's table shows.

**Prefixes for the other problems**

| Problem | Requirements | Prefixes |
| --- | --- | --- |
| (b) 150.210.0.0/16 | 2000, 500, 100 | /21, /23, /25 |
| (c) 125.0.0.0/8 | 1000, 200, 100 | /22, /24, /25 |
| (d) 217.84.19.0/24 | 30, 10, 2 | /27, /28, /30 |
| (e) 180.32.64.0/23 | 120, 50, 10 | /25, /26, /28 |
| (f) 152.227.160.0/21 | 500, 80, 5 | /23, /25, /29 |

**Placing them, using (b) as the pattern:** /21 is 2048 addresses, so it covers 150.210.0.0–150.210.7.255. The /23 (512 addresses) starts next at 150.210.8.0 and covers up to 9.255. The /25 (128 addresses) starts at 150.210.10.0. The same left-to-right placement solves (c) to (f); your manual's Observations table already lists three valid layouts per problem, which I checked and found consistent.

**Check yourself:** blocks must not overlap, each must start on a multiple of its size, and all must fit inside the parent block.

---

## Final checklist

- Screenshots attached for every figure slot in all 12 manuals.
- Observations tables filled with your own values (especially Practical 11).
- Test accounts deleted after Practical 2; network adapters back to DHCP after Practical 4.
- Packet Tracer files saved for Practicals 5–10.
