# Practical 07: Functioning of a Switch & LAN Simulation Using Switch

**Course:** M.Tech Cyber Security — Module I: Networks & Security (Course Code: MBA101)

## Aim

To understand the Layer-2 operation of an Ethernet switch, inspect its MAC address table, and simulate a switched LAN in Cisco Packet Tracer.

## Prerequisites & Tools Used

* Cisco Packet Tracer
* Cisco Catalyst 2960-24TT Switch (`Switch0`), 3 PCs (`PC0`, `PC1`, `PC2`), Copper Straight-Through Cables

## Step-by-Step Execution

1. **Build the Switched LAN:**
   * Go to **Network Devices** $\rightarrow$ **Switches** $\rightarrow$ place a **2960-24TT** switch (`Switch0`).
   * Place three PCs (`PC0`, `PC1`, `PC2`).
   * Connect using **Copper Straight-Through** cables:
     * `PC0` (`Fa0`) $\rightarrow$ `Switch0` (`Fa0/1`)
     * `PC1` (`Fa0`) $\rightarrow$ `Switch0` (`Fa0/2`)
     * `PC2` (`Fa0`) $\rightarrow$ `Switch0` (`Fa0/3`)
   * Wait ~30 seconds (or click **Fast Forward Time**) until all orange port LEDs turn **green**.

2. **Configure Static IPv4 Addresses:**
   * `PC0`: `192.168.10.1` / `255.255.255.0`
   * `PC1`: `192.168.10.2` / `255.255.255.0`
   * `PC2`: `192.168.10.3` / `255.255.255.0`

3. **Generate Traffic & Inspect MAC Address Table:**
   * From `PC0` Command Prompt, run `ping 192.168.10.2` and `ping 192.168.10.3` so the switch learns all MAC addresses.
   * Click `Switch0` $\rightarrow$ **CLI** tab $\rightarrow$ press **Enter** and run:
     ```ios
     Switch> show mac-address-table
     ```
   * Verify that dynamic MAC entries appear mapped to `Fa0/1`, `Fa0/2`, and `Fa0/3`.

4. **Verify Unicast Forwarding in Simulation Mode:**
   * Switch to **Simulation** mode and send a **Simple PDU** from `PC0` to `PC1`. Step forward and confirm `Switch0` sends the frame **only** to `PC1` (not `PC2`).