# Practical 04: DHCP Server Lease Operations: Release & Renew IP Address

**Course:** M.Tech Cyber Security — Module I: Networks & Security (Course Code: MBA101)

## Aim

To release an active Dynamic Host Configuration Protocol (DHCP) IPv4 lease and request a renewed IP address on a laptop.

## Prerequisites & Tools Used

* Windows 10/11 Laptop (or Linux client)
* Wi-Fi Router / DHCP-enabled network
* Command Prompt (Administrator)

## Step-by-Step Execution

1. **Open Command Prompt as Administrator:**
   * Search `cmd`, right-click, and select **Run as administrator**.

2. **Record Current IP Configuration:**
   * Run:
     ```cmd
     ipconfig /all
     ```
   * Note the active adapter name and its current IPv4 address, subnet mask, and DHCP parameters.

3. **Release the Current Lease:**
   * Run:
     ```cmd
     ipconfig /release
     ```
   * This sends a `DHCPRELEASE` packet and clears the dynamic IPv4 lease on DHCP-enabled adapters.

4. **Renew the Lease & Verify:**
   * Run:
     ```cmd
     ipconfig /renew
     ```
   * Run `ipconfig /all` again to verify that a valid IPv4 address, subnet mask, and gateway have been re-acquired.