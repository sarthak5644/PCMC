# Practical 05: Basics of Cisco Packet Tracer & Peer-to-Peer Network

**Course:** M.Tech Cyber Security — Module I: Networks & Security (Course Code: MBA101)

## Aim

To understand the workspace and simulation modes of Cisco Packet Tracer and construct a direct peer-to-peer (P2P) network between two PCs.

## Prerequisites & Tools Used

* Cisco Packet Tracer (v7.x or v8.x)
* Two End Devices (`PC0`, `PC1`) and Copper Cross-Over Cable

## Step-by-Step Execution

1. **Place Devices:**
   * Open Cisco Packet Tracer.
   * From the bottom-left device panel, select **End Devices** $\rightarrow$ drag two **PCs** (`PC0` and `PC1`) onto the workspace.

2. **Connect via Cross-Over Cable:**
   * Click the lightning bolt icon (**Connections**) $\rightarrow$ select **Copper Cross-Over** (dashed black line).
   * Click `PC0` $\rightarrow$ **FastEthernet0**, then click `PC1` $\rightarrow$ **FastEthernet0**. Ensure both link triangles turn **green**.

3. **Configure Static IPv4 Addresses:**
   * Click `PC0` $\rightarrow$ **Desktop** tab $\rightarrow$ **IP Configuration**:
     * IPv4 Address: `192.168.1.1`
     * Subnet Mask: `255.255.255.0`
   * Click `PC1` $\rightarrow$ **Desktop** tab $\rightarrow$ **IP Configuration**:
     * IPv4 Address: `192.168.1.2`
     * Subnet Mask: `255.255.255.0`

4. **Verify Connectivity:**
   * Open `PC0` $\rightarrow$ **Desktop** $\rightarrow$ **Command Prompt** and run:
     ```cmd
     ping 192.168.1.2
     ```