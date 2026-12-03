# Practical 10: Address Resolution Protocol (ARP) Operation in Simple LAN

**Course:** M.Tech Cyber Security — Module I: Networks & Security (Course Code: MBA101)

## Aim

To construct a simple Ethernet LAN and analyze the broadcast request and unicast reply operation of Address Resolution Protocol (ARP) in Cisco Packet Tracer.

## Prerequisites & Tools Used

* Cisco Packet Tracer
* Cisco 2960-24TT Switch (`Switch0`), End Devices (`PC0`, `PC1`, `PC2`), Copper Straight-Through Cables

## Step-by-Step Execution

1. **Build the LAN Topology:**
   * Place one **2960-24TT Switch** (`Switch0`) and three PCs (`PC0`, `PC1`, `PC2`).
   * Connect all three PCs to `Switch0` (`Fa0/1`, `Fa0/2`, `Fa0/3`) using **Copper Straight-Through** cables.

2. **Configure IPv4 Addresses (`192.168.5.0/24`):**
   * `PC0`: `192.168.5.1` / `255.255.255.0`
   * `PC1`: `192.168.5.2` / `255.255.255.0`
   * `PC2`: `192.168.5.3` / `255.255.255.0`

3. **Verify Empty ARP Cache:**
   * Open `PC0` $\rightarrow$ **Desktop** $\rightarrow$ **Command Prompt** and run:
     ```cmd
     arp -a
     ```
   * Confirm output reads: `No ARP Entries Found.`

4. **Trace ARP Broadcast & Unicast Reply in Simulation Mode:**
   * Switch to **Simulation** mode (bottom-right).
   * Click **Add Simple PDU** $\rightarrow$ click `PC0` (source) $\rightarrow$ click `PC1` (destination).
   * Click **Capture / Forward** step-by-step in the Simulation Panel:
     1. Notice two envelopes appear at `PC0`: **ICMP** (waiting) and **ARP** (green/colored, active).
     2. `PC0` sends the **ARP Request** (`FF:FF:FF:FF:FF:FF`) to `Switch0`.
     3. `Switch0` floods the ARP Request to both `PC1` and `PC2`.
     4. `PC2` drops the ARP Request (red X), while `PC1` accepts it and sends a **unicast ARP Reply** back through `Switch0` to `PC0`.
     5. Once `PC0` caches `PC1`'s MAC address, the **ICMP** packet is delivered exclusively to `PC1`.

5. **Confirm Dynamic ARP Table Entry:**
   * Switch back to **Realtime** mode, open `PC0` Command Prompt, and run:
     ```cmd
     arp -a
     ```
   * Confirm `192.168.5.2` is now mapped dynamically to `PC1`'s Physical (MAC) Address.