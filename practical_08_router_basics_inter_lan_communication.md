# Practical 08: Router Basics & Inter-LAN Communication

**Course:** M.Tech Cyber Security — Module I: Networks & Security (Course Code: MBA101)

## Aim

To understand Layer-3 routing principles and configure inter-LAN communication between two distinct subnets using a router in Cisco Packet Tracer.

## Prerequisites & Tools Used

* Cisco Packet Tracer
* Cisco 1941 Router (`Router0`), 2 Switches (`2960-24TT`), 2 PCs (`PC0`, `PC1`), Copper Straight-Through Cables

## Step-by-Step Execution

1. **Build Dual-LAN Topology:**
   * Place one **1941 Router** (`Router0`), two **2960-24TT Switches** (`Switch0`, `Switch1`), and two PCs (`PC0`, `PC1`).
   * Connect via **Copper Straight-Through** cables:
     * **LAN 1:** `PC0` (`Fa0`) $\rightarrow$ `Switch0` (`Fa0/1`), and `Switch0` (`Fa0/2`) $\rightarrow$ `Router0` (`GigabitEthernet0/0`)
     * **LAN 2:** `PC1` (`Fa0`) $\rightarrow$ `Switch1` (`Fa0/1`), and `Switch1` (`Fa0/2`) $\rightarrow$ `Router0` (`GigabitEthernet0/1`)

2. **Configure Host IPv4 Addresses & Default Gateways:**
   * `PC0` (**Desktop** $\rightarrow$ **IP Configuration**):
     * IPv4 Address: `192.168.1.10`
     * Subnet Mask: `255.255.255.0`
     * Default Gateway: `192.168.1.1`
   * `PC1` (**Desktop** $\rightarrow$ **IP Configuration**):
     * IPv4 Address: `192.168.2.10`
     * Subnet Mask: `255.255.255.0`
     * Default Gateway: `192.168.2.1`

3. **Configure Router Interfaces via CLI:**
   * Click `Router0` $\rightarrow$ **CLI** tab (type `no` if prompted for initial configuration dialog).
   * Execute:
     ```ios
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

4. **Verify Inter-LAN Routing:**
   * Open `PC0` $\rightarrow$ **Desktop** $\rightarrow$ **Command Prompt** and run:
     ```cmd
     ping 192.168.2.10
     ```
   * Wait for replies from `192.168.2.10` across the router.