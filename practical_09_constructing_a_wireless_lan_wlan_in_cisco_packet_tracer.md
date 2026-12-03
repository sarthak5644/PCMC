# Practical 09: Constructing a Wireless LAN (WLAN) in Cisco Packet Tracer

**Course:** M.Tech Cyber Security — Module I: Networks & Security (Course Code: MBA101)

## Aim

To construct an infrastructure-mode Wireless LAN (WLAN) using a wireless router and enable encrypted wireless communication between PCs.

## Prerequisites & Tools Used

* Cisco Packet Tracer
* Wireless Router (`Linksys WRT300N`), 2 Laptops (`Laptop0`, `Laptop1`) with `WPC300N` wireless NIC modules

## Step-by-Step Execution

1. **Place Wireless Router & Laptops:**
   * Go to **Network Devices** $\rightarrow$ **Wireless Devices** $\rightarrow$ place **WRT300N** (`Wireless Router0`).
   * Go to **End Devices** $\rightarrow$ place two **Laptops** (`Laptop0` and `Laptop1`).

2. **Install Wireless NIC Modules (`WPC300N`) on Both Laptops:**
   * Click `Laptop0` $\rightarrow$ **Physical** tab.
   * Click the **power button** on the laptop chassis to turn it **OFF** (green light goes out).
   * Drag the existing wired Ethernet module (`PT-LAPTOP-NM-1CFE`) out of the slot into the left module list to remove it.
   * Select **WPC300N** from the module list and drag it into the empty slot.
   * Click the **power button** again to turn `Laptop0` **ON**.
   * **Repeat this exact hardware swap for `Laptop1`.**

3. **Configure SSID & WPA2-PSK Security on WRT300N:**
   * Click `Wireless Router0` $\rightarrow$ **GUI** tab $\rightarrow$ **Wireless** $\rightarrow$ **Basic Wireless Settings**:
     * Set **Network Name (SSID)** to `StudentLab` and click **Save Settings** at the bottom.
   * Go to **Wireless** $\rightarrow$ **Wireless Security**:
     * Security Mode: **WPA2 Personal**
     * Encryption: **AES**
     * Passphrase: `Password123`
     * Click **Save Settings** at the bottom.

4. **Connect Laptops & Test WLAN:**
   * Click `Laptop0` $\rightarrow$ **Desktop** $\rightarrow$ **PC Wireless** $\rightarrow$ **Connect** tab $\rightarrow$ click **Refresh** $\rightarrow$ select `StudentLab` $\rightarrow$ click **Connect** $\rightarrow$ enter Pre-shared Key `Password123` $\rightarrow$ click **Connect**.
   * Repeat for `Laptop1`. Dashed wireless waves will appear between both laptops and `Wireless Router0`.
   * Open `Laptop0` Command Prompt, run `ipconfig` to confirm a DHCP address (e.g., `192.168.0.101`), and ping `Laptop1`'s assigned DHCP IP address.