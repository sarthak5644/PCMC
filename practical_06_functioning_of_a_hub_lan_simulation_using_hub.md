# Practical 06: Functioning of a Hub & LAN Simulation Using Hub

**Course:** M.Tech Cyber Security — Module I: Networks & Security (Course Code: MBA101)

## Aim

To understand the Layer-1 operation of an Ethernet hub and simulate a Local Area Network (LAN) using a hub in Cisco Packet Tracer.

## Prerequisites & Tools Used

* Cisco Packet Tracer
* PT-Hub (`Hub0`), 3 End Devices (`PC0`, `PC1`, `PC2`), Copper Straight-Through Cables

## Step-by-Step Execution

1. **Build the Topology:**
   * Go to **Network Devices** $\rightarrow$ **Hubs** $\rightarrow$ drag **PT-Hub** (`Hub0`) onto the workspace.
   * Go to **End Devices** $\rightarrow$ place three PCs (`PC0`, `PC1`, `PC2`).
   * Use **Copper Straight-Through** cables (solid black line) to connect `PC0`, `PC1`, and `PC2` (`FastEthernet0`) to `Hub0` (`Port 0`, `Port 1`, `Port 2`).

2. **Assign IPv4 Addresses:**
   * `PC0`: `192.168.1.1` / `255.255.255.0`
   * `PC1`: `192.168.1.2` / `255.255.255.0`
   * `PC2`: `192.168.1.3` / `255.255.255.0`

3. **Simulate Hub Flooding:**
   * Switch from **Realtime** to **Simulation** mode (bottom-right corner).
   * Click the **Add Simple PDU** (closed envelope icon) on the toolbar.
   * Click `PC0` (source) and then `PC1` (destination).
   * Click **Capture / Forward** repeatedly in the Simulation Panel: observe `Hub0` duplicating and flooding the frame to **both** `PC1` (green checkmark) and `PC2` (red X, dropped due to MAC mismatch).