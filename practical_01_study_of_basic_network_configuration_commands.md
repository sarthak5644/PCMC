# Practical 01: Study of Basic Network & Configuration Commands

**Course:** M.Tech Cyber Security — Module I: Networks & Security (Course Code: MBA101)

## Aim

To study and execute basic network and configuration commands: `ipconfig`, `ping`, `traceroute`/`tracert`, `pathping`, `nslookup`, and command help utilities (`/?` or `--help`).

## Prerequisites & Tools Used

* Windows 10/11 or Linux Operating System
* Command Prompt (CMD) / Linux Terminal
* Active Internet Connection

## Step-by-Step Execution

1. **Open Command Prompt:**
   * Press `Win + R`, type `cmd`, and press **Enter** (or search *Command Prompt* in the Start Menu and run as Administrator).

2. **Inspect Network Adapter Configuration:**
   * Run:
     ```cmd
     ipconfig /all
     ```
   * Note down your active adapter's **IPv4 Address**, **Subnet Mask**, **Default Gateway**, and **Physical (MAC) Address**.

3. **Test Reachability (ICMP):**
   * Run:
     ```cmd
     ping google.com
     ```
   * Observe the 4 ICMP Echo Replies, Round-Trip Time (RTT in ms), and `0% loss`.

4. **Trace Network Hops & Compute Packet Loss:**
   * Run `tracert` to see router hops:
     ```cmd
     tracert google.com
     ```
   * Run `pathping` (wait ~25 seconds for statistics to compute):
     ```cmd
     pathping google.com
     ```

5. **Perform DNS Resolution & Check Command Help:**
   * Resolve domain IP records:
     ```cmd
     nslookup google.com
     ```
   * View built-in command flags:
     ```cmd
     ping /?
     ipconfig /?
     ```