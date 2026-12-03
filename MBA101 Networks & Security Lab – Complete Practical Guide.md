# MBA101 Networks & Security Lab – Complete Practical Guide

M.Tech Cyber Security · Semester 1 · 12 practicals · step-by-step from basics, theory for writing, and viva questions

## How to use this guide

Every practical follows the same pattern as your lab manual: **Aim → Theory → Steps → What to capture → Viva questions**. Copy the Theory into your journal, follow the Steps on your own laptop, and paste your own screenshots under the Figure captions.

- Practicals 1–4: only your laptop (plus a phone for Practical 3).
- Practicals 5–10: Cisco Packet Tracer.
- Practical 11: Wireshark. Practical 12: pen-and-paper subnetting.
- Your manuals contain sample observation values (IPs, MACs, latency). Your numbers will be different, so write what *you* see on your screen. Practical 11 has blanks that you must fill from your own capture.

## One-time setup (do this first)

1. **Admin Command Prompt:** Start → type `cmd` → right-click *Command Prompt* → *Run as administrator*. Practicals 1, 2 and 4 need it.
2. **Cisco Packet Tracer:** free from Cisco Networking Academy (create a free account at netacad.com or skillsforall.com → Resources → Download Packet Tracer). Install version 8.x and sign in once.
3. **Wireshark:** download from wireshark.org. Keep the default options and let it install **Npcap** (the capture driver).
4. **Screenshots:** press `Win + Shift + S`, drag over the area, paste into Word. Label each one *Figure X.Y* exactly as in the manual.
5. **Save work:** in Packet Tracer press `Ctrl + S` and keep one `.pkt` file per practical in case your teacher asks for it.

## Packet Tracer in 5 minutes (needed for Practicals 5–10)

- **Add a device:** bottom-left panel → pick a category (End Devices, Network Devices…) → pick the sub-category → drag the device onto the workspace.
- **Add a cable:** bottom-left *Connections* (lightning-bolt icon) → choose the cable → click device 1 and pick its port → click device 2 and pick its port.
- **Link-light colours:** green = working, red = down or wrong cable, amber = switch port still starting (wait about 30 seconds or press the fast-forward button).
- **Configure a PC:** click the PC → *Desktop* tab → *IP Configuration* (set addresses) or *Command Prompt*.
- **Configure a router or switch:** click it → *CLI* tab.
- **Realtime vs Simulation:** toggle at the bottom-right. In Simulation mode you step through each packet with *Capture / Forward*.
- **Simple PDU:** the closed-envelope icon on the right toolbar. Click it, then click the source device, then the destination.

| Cable | Use for | Memory trick |
| --- | --- | --- |
| Copper Straight-Through | PC ↔ Switch, PC ↔ Hub, Switch ↔ Router | Different kinds of device → straight |
| Copper Cross-Over | PC ↔ PC, PC ↔ Router, Switch ↔ Switch | Same kind of device → cross |
| Console (light blue) | PC ↔ console port of router/switch | Management only |

---

## Practical 1 — Basic Network & Configuration Commands

**Aim:** To study and execute `ipconfig`, `ping`, `tracert`, `pathping`, `nslookup` and the command-help options.

### Theory (for writing)

- **ipconfig** displays the TCP/IP configuration of every network adapter: IPv4/IPv6 address, subnet mask, default gateway, DNS servers, and with `/all` also the MAC (physical) address and DHCP details. Linux equivalent: `ip addr` or `ifconfig`.
- **ping** tests Layer-3 reachability and measures round-trip time using ICMP Echo Request (type 8) and Echo Reply (type 0).
- **tracert / traceroute** lists every router (hop) on the path to a destination. It sends packets with TTL = 1, 2, 3 …; the router where TTL reaches 0 drops the packet and returns an ICMP *Time Exceeded* message, which reveals its address.
- **pathping** combines ping and tracert: it first traces the route, then pings every hop for about 25 seconds and reports packet loss and latency per hop.
- **nslookup** queries a DNS server to translate a domain name into an IP address (A record = IPv4, AAAA = IPv6) and can also show MX, NS and other records.
- **/? or --help** shows the syntax and switches of a command.

### Steps

1. Open Command Prompt (Windows) or Terminal (Linux).
2. Run `ipconfig`, then `ipconfig /all`. Note the host name, active adapter (Wi-Fi/Ethernet), IPv4 address, subnet mask, default gateway, DNS server, physical (MAC) address and whether DHCP is enabled.
3. Run `ping 127.0.0.1` (loopback, tests your own TCP/IP stack), `ping 8.8.8.8` (internet without DNS) and `ping google.com` (internet plus DNS). Note packets sent/received/lost and minimum/maximum/average time. For a longer test: `ping -n 10 google.com`.
4. Run `tracert google.com` and note the number of hops. A `*` means that router did not answer ICMP, which is normal. Linux: `traceroute google.com`.
5. Run `pathping google.com`. It takes a few minutes; wait for *Trace complete*.
6. Run `nslookup google.com`. Try `nslookup -type=mx google.com` as well.
7. Run `ping /?` and `ipconfig /?` (Linux: `ping --help`, `man ping`).

### What to capture

- Figure 1.1: help output of `ping /?` and `ipconfig /?`
- Figure 1.2: `ping`, `pathping` and `nslookup` against google.com
- Figure 1.3: `ipconfig /all`
- Observation table: write the IP, mask, gateway, hop count, average RTT, packet loss and the resolved IP addresses you saw.

### Viva questions

- **Which protocol does ping use?** ICMP (Echo Request and Echo Reply). It works at the Network layer.
- **How does tracert find the path?** By increasing the TTL one at a time; each router that discards the packet replies with ICMP Time Exceeded.
- **ping vs pathping?** ping gives end-to-end result only; pathping gives per-hop loss and latency over a longer sample.
- **What is 127.0.0.1?** The loopback address; traffic never leaves your machine.
- **What is a default gateway?** The router a host uses to reach networks outside its own subnet.
- **What does TTL=128 suggest?** Windows hosts start at 128 (Linux at 64); each hop reduces it by 1.
- **What is DNS and which records exist?** DNS maps names to IPs. A, AAAA, MX (mail), NS (name server), CNAME (alias), PTR (reverse lookup).
- **What does *Non-authoritative answer* mean in nslookup?** The answer came from a resolver's cache, not directly from the domain's own name server.
- **Useful extras:** `ipconfig /flushdns` clears the DNS cache; `ipconfig /displaydns` shows it.

---

## Practical 2 — User Profiles & OS Permissions

**Aim:** To create and manage local users/groups and configure file and folder permissions in Windows and Linux.

### Theory (for writing)

- **User accounts and groups** uniquely identify users, enforce authentication and control privileges through group membership (Administrators vs Users in Windows; root/sudo vs normal users in Linux).
- **Linux permissions:** every file has an owner, a group and others, each with read (r = 4), write (w = 2) and execute (x = 1). `chmod 755` means owner rwx, group r-x, others r-x. `chown` changes owner/group; `usermod` changes a user's group membership.
- **Windows permissions:** controlled by Access Control Lists (ACLs) set through *Properties → Security* or the `icacls` command. This is *discretionary access control*: the owner decides who gets access.

### Steps — Part A: Windows (Command Prompt as Administrator)

1. List existing users: `net user`
2. Create a user: `net user student1 LabPass@123 /add`
3. View details: `net user student1`
4. Check group membership: `net localgroup Users`. Now run `net localgroup Users student1 /add`. You will get *System error 1378* because new users are already in *Users*; this is expected, so screenshot it.
5. Optional: make the user an administrator with `net localgroup Administrators student1 /add`.
6. Create a folder: `mkdir C:\LabDir`, then view its permissions with `icacls C:\LabDir`.
7. Deny writing to student1: `icacls C:\LabDir /deny student1:(W)`. Check again with `icacls C:\LabDir`.
8. GUI way: right-click the folder → *Properties → Security → Edit* to see the same entries.
9. Test: `runas /user:student1 cmd`, enter the password, then try `echo test > C:\LabDir\a.txt`. You should get *Access is denied*.
10. Clean up if required: `icacls C:\LabDir /remove:d student1` and `net user student1 /delete`.

`icacls` codes: F = full, M = modify, RX = read and execute, R = read, W = write.

### Steps — Part B: Linux (Ubuntu terminal)

1. Create user: `sudo adduser student1` (set a password, press Enter for the other questions).
2. Check: `id student1` and `groups student1`.
3. Give admin rights: `sudo usermod -aG sudo student1`, then run `groups student1` again. (On RHEL/CentOS use `useradd` and the group `wheel`.)
4. Create a directory: `mkdir /tmp/lab_dir` and view it with `ls -ld /tmp/lab_dir`.
5. Set permissions: `chmod 755 /tmp/lab_dir`, then `ls -ld /tmp/lab_dir`.
6. Set ownership: `sudo chown student1:student1 /tmp/lab_dir`, then `ls -ld /tmp/lab_dir`.
7. Show denied access: create a second user `sudo adduser student2`, then run `sudo -u student2 ls /tmp/lab_dir` (works, others have r-x) and `sudo -u student2 touch /tmp/lab_dir/x` (fails: *Permission denied*, others have no write).
8. Optional: `chmod 700 /tmp/lab_dir` and repeat the `ls` test to show access is now blocked.

| chmod | Meaning |
| --- | --- |
| 755 | rwxr-xr-x |
| 644 | rw-r--r-- |
| 700 | rwx------ |
| 777 | rwxrwxrwx (unsafe) |

### What to capture

Figure 2.1: creating `student1` and group membership (CLI). Add screenshots of `icacls` output, `ls -ld` before/after chmod and chown, and the *Access denied* / *Permission denied* test.

### Viva questions

- **User vs group?** A user is one identity; a group is a collection of users sharing permissions.
- **What does chmod 755 mean?** Owner full access; group and others read and execute.
- **Where are Linux users and passwords stored?** `/etc/passwd` (account info) and `/etc/shadow` (hashed passwords, root-readable only); groups are in `/etc/group`.
- **chmod vs chown?** chmod changes permissions; chown changes ownership.
- **What is sudo?** Runs a single command with root privileges.
- **What is an ACL?** A list of entries stating which user/group is allowed or denied which operation on an object.
- **What is the principle of least privilege?** Give users only the access needed for their job.
- **DAC vs MAC vs RBAC?** DAC: owner decides. MAC: system policy decides (e.g. SELinux). RBAC: access depends on role.
- **Why did error 1378 appear?** The account was already a member of that local group.

---

## Practical 3 — Wireless File Transfer (Laptop ↔ Mobile)

**Aim:** To transfer files wirelessly between a laptop and a mobile device using Bluetooth and Wi-Fi.

### Theory (for writing)

- **Bluetooth** works in the 2.4 GHz ISM band using Frequency-Hopping Spread Spectrum (FHSS), range about 10 m, and transfers files using the OBEX protocol at modest speed. Devices must be *paired* first (passkey/PIN confirmation).
- **Wi-Fi / hotspot transfer** uses IEEE 802.11 radio (2.4/5 GHz) on a shared WLAN or Wi-Fi Direct link, giving much higher throughput. Tools: Quick Share / Nearby Share, SMB, FTP or a local web server.
- Security: pairing and WPA2/WPA3 encryption protect the link; unencrypted or unpaired links can be attacked (see viva).

### Steps — Method 1: Bluetooth

1. Turn on Bluetooth on laptop and phone. On Windows: *Settings → Bluetooth & devices → Add device → Bluetooth*.
2. Select the phone, confirm that the passkey shown on both screens matches, accept on both.
3. Press `Win + R`, type `fsquirt`, Enter. Choose *Send files*, select the paired phone, browse to a sample file, click *Next*, and accept on the phone.
4. Note the file size and time taken.

**Important:** iPhones do not support Bluetooth file transfer (OBEX) to Windows. If your phone is an iPhone, either use an Android phone for Method 1, or show the successful pairing screenshot and do the actual transfer with Method 2. Write only what actually happened in your observation table.

### Steps — Method 2: Wi-Fi / hotspot

1. Connect laptop and phone to the same Wi-Fi network or to the phone's hotspot.
2. **Android phone:** install *Quick Share for Windows* on the laptop and send a file both ways.
3. **iPhone or any phone (works everywhere):** find the laptop IP with `ipconfig`, create a test folder, run `python -m http.server 8000` inside it, then open `http://<laptop-IP>:8000` in the phone browser and download the file. Alternatively use the free app *LocalSend* on both devices.
4. Note file size, time taken and connection status.

**Throughput = file size ÷ time.** Example: 50 MB in 4 s ≈ 12.5 MB/s. Bluetooth typically gives only a few hundred KB/s; Wi-Fi gives several MB/s or more.

### What to capture

Figure 3.1: the transfer in progress or completed on laptop and phone (pairing screen, `fsquirt` wizard, Quick Share or browser download). Fill the table with medium, device, speed, status and security notes.

### Viva questions

- **Which frequency band does Bluetooth use?** 2.4 GHz ISM band, with frequency hopping.
- **Why FHSS?** Hopping across channels reduces interference and eavesdropping.
- **Bluetooth vs Wi-Fi range and speed?** Bluetooth: about 10 m, low speed. Wi-Fi: tens of metres, much higher speed.
- **What is pairing?** Exchanging keys between two devices to create a trusted, encrypted link.
- **Name Bluetooth attacks.** Bluejacking (unsolicited messages), bluesnarfing (stealing data), bluebugging (taking control).
- **What is Wi-Fi Direct?** Device-to-device Wi-Fi without a router.
- **Which Wi-Fi bands exist?** 2.4 GHz (longer range) and 5 GHz (faster, shorter range); newer standards add 6 GHz.
- **What is a piconet?** A small Bluetooth network of one master and up to seven active slaves.

---

## Practical 4 — DHCP Lease: Release & Renew

**Aim:** To release an active DHCP IPv4 lease and request a new one.

### Theory (for writing)

- **DHCP** automatically gives hosts an IP address, subnet mask, default gateway and DNS server. It uses UDP port 67 (server) and 68 (client).
- **DORA process:** DHCP **D**iscover (client broadcasts) → **O**ffer (server proposes an address) → **R**equest (client accepts) → **A**cknowledge (server confirms and starts the lease).
- `ipconfig /release` sends a DHCPRELEASE and gives up the address; `ipconfig /renew` asks the DHCP server for a fresh lease.

### Steps

1. Connect the laptop to Wi-Fi or a mobile hotspot (a DHCP network).
2. Open Command Prompt as Administrator and run `ipconfig /all`. Record the IPv4 address, subnet mask, default gateway, DHCP server, DNS server, lease obtained and lease expires times. (Figure 4.3 style screenshot.)
3. Run `ipconfig /release` (Figure 4.2). Run `ipconfig /all` again to show the address is gone.
4. Run `ipconfig /renew` (Figure 4.1). Run `ipconfig /all` again and compare with step 2.

**Tip:** a VirtualBox *Host-Only* adapter has a fixed address, so release/renew does nothing to it. For a meaningful observation, make sure the **Wi-Fi** adapter is connected and look at that adapter's section. To target it directly: `ipconfig /release "Wi-Fi"` and `ipconfig /renew "Wi-Fi"`. The address may come back the same because DHCP servers often re-issue the previous one; that is normal, and the lease times will have changed.

**Optional (impresses examiners):** run Wireshark with filter `dhcp` while renewing to see the DORA packets.

### What to capture

Figures 4.1–4.3 and a before/after table of IPv4 address, mask, gateway, DHCP server, lease times.

### Viva questions

- **Expand DORA.** Discover, Offer, Request, Acknowledge.
- **Which ports does DHCP use?** UDP 67 (server), 68 (client).
- **What is a lease?** The time a client may keep an address; it tries to renew at 50% of the lease time.
- **What is APIPA?** If no DHCP server answers, Windows self-assigns 169.254.x.x.
- **What is a DHCP scope/pool?** The range of addresses the server can hand out.
- **Static vs dynamic IP?** Static is set manually; dynamic comes from DHCP.
- **Security issues?** Rogue DHCP server and DHCP starvation attacks; defence: DHCP snooping on switches.
- **Why is Discover a broadcast?** The client has no IP address and does not know the server yet.

---

## Practical 5 — Packet Tracer Basics & Peer-to-Peer Network

**Aim:** To learn the Packet Tracer workspace and build a direct peer-to-peer network between two PCs.

### Theory (for writing)

- **Cisco Packet Tracer** is a network simulator for designing topologies, configuring Cisco IOS devices and inspecting packets (PDUs) in Realtime and Simulation modes.
- **Peer-to-peer (P2P)** connects two hosts directly with no switch or router. Both PCs transmit on pins 1–2 and receive on pins 3–6, so a **copper cross-over cable** (which swaps these pairs) is needed.

### Steps

1. Open Packet Tracer. In *End Devices* drag two **PC** icons onto the workspace (PC0, PC1).
2. In *Connections* choose **Copper Cross-Over** (dashed black line). Click PC0 → *FastEthernet0*, then click PC1 → *FastEthernet0*. Wait for green link lights (Figure 5.1).
3. Click PC0 → *Desktop* → *IP Configuration* → *Static*: IPv4 `192.168.1.1`, Subnet Mask `255.255.255.0`.
4. Click PC1 → same steps: IPv4 `192.168.1.2`, Subnet Mask `255.255.255.0`.
5. On PC0 open *Desktop → Command Prompt* and run `ping 192.168.1.2` (Figure 5.2). The first reply may time out while ARP resolves; the next ones succeed.
6. Optional: delete the cable, use a Straight-Through cable instead, and observe the link lights.

### What to capture

Figure 5.1: topology with green lights. Figure 5.2: successful ping (Sent = 4, Received = 4, Lost = 0, TTL = 128).

### Viva questions

- **Why a cross-over cable?** Both PCs transmit on the same pins; cross-over connects one side's transmit to the other's receive.
- **P2P vs client-server?** In P2P both nodes are equal; in client-server one provides services to many clients.
- **What is a subnet mask?** It separates the network part from the host part of an IP address.
- **Why must both PCs be in the same network?** Without a router, a host can only talk directly to addresses inside its own subnet.
- **What is a PDU?** Protocol Data Unit: the data at a given layer (segment, packet, frame, bits).
- **Realtime vs Simulation mode?** Realtime runs the network at normal speed; Simulation lets you step through every packet.
- **Why TTL = 128?** The default starting TTL on Windows PCs.
