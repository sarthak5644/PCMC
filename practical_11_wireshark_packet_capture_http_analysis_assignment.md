# Practical 11: Wireshark Packet Capture & HTTP Analysis Assignment

**Course:** M.Tech Cyber Security — Module I: Networks & Security (Course Code: MBA101)

## Aim

To capture live network traffic using Wireshark, identify observed protocols, measure HTTP GET-to-OK response latency, extract client/server IP addresses, and print selected packets.

## Prerequisites & Tools Used

* Wireshark (v4.x from `https://www.wireshark.org/`)
* Laptop/PC with active Internet access
* Web Browser (Chrome / Firefox / Edge)

## Step-by-Step Execution

1. **Start Packet Capture in Wireshark:**
   * Launch **Wireshark**.
   * Double-click your active network interface (e.g., **Wi-Fi** or **Ethernet**) to start live packet capture.

2. **Generate Unencrypted HTTP & Web Traffic:**
   * Open your web browser (preferably in an Incognito/Private window so cached pages do not skip network requests).
   * Visit `http://example.com` (or `http://neverssl.com`) to generate clear-text HTTP GET and HTTP 200 OK traffic, and also visit `https://www.google.com` to observe DNS, TLS, and QUIC protocols.
   * Return to Wireshark and click the red square (**Stop Capturing Packets**) on the top-left toolbar.

3. **Configure Time Display & Identify Observed Protocols (Question a):**
   * Go to the top menu: **View** $\rightarrow$ **Time Display Format** $\rightarrow$ select **Seconds Since Beginning of Capture**.
   * Look through the **Protocol** column in the unfiltered packet list and note down all observed protocols (e.g., `Ethernet II`, `ARP`, `DNS`, `TCP`, `UDP`, `HTTP`, `TLSv1.3`, `QUIC`, `ICMP`, `DHCP`).

4. **Filter HTTP Traffic & Calculate Latency (Question b):**
   * Click the **Display Filter** bar at the top, type `http` (or `http.request.method == "GET" || http.response.code == 200`), and press **Enter**.
   * Locate the `GET / HTTP/1.1` packet sent to `example.com` and record its **Time** value ($T_{\text{GET}}$) and Packet Number.
   * Locate the corresponding `HTTP/1.1 200 OK` response packet from the server and record its **Time** value ($T_{200\text{ OK}}$) and Packet Number.
   * Calculate the HTTP GET-to-200 OK round-trip latency:
     $$\text{Latency} = T_{200\text{ OK}} - T_{\text{GET}}$$

5. **Extract Client & Server IP Addresses (Question c):**
   * Select the `HTTP GET` packet and expand the **Internet Protocol Version 4 (IPv4)** section in the middle Packet Details pane:
     * **Source IP:** Your local client IP address.
     * **Destination IP:** The web server's IP address (`example.com`).

6. **Print / Export Selected Packets (Question d):**
   * Select the `HTTP GET` packet $\rightarrow$ go to **File** $\rightarrow$ **Print** $\rightarrow$ under *Packet Range*, select **Selected packet only** $\rightarrow$ print or save as PDF (`Microsoft Print to PDF`).
   * Repeat **File** $\rightarrow$ **Print** $\rightarrow$ **Selected packet only** for the `HTTP 200 OK` packet.