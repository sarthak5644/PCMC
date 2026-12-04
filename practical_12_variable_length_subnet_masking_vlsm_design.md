# Practical 12: Variable Length Subnet Masking (VLSM) Design

**Course:** M.Tech Cyber Security — Module I: Networks & Security (Course Code: MBA101)

## Aim

To calculate optimal Variable Length Subnet Masking (VLSM) allocations and identify the 3 best efficient, non-overlapping subnet combinations for given IPv4 network blocks.

## Prerequisites & Tools Used

* IPv4 Subnetting Reference Sheet
* Scientific Calculator / Binary Conversion Worksheet

## Step-by-Step Execution

1. **Sort Host Requirements in Descending Order:**
   * Always allocate the **largest** subnet first and the **smallest** subnet last to avoid address fragmentation and boundary collisions.

2. **Calculate Host Bits ($h$), Prefix Length, and Block Size:**
   * For each required usable host count ($H$), find the smallest integer $h$ such that:
     $$2^h - 2 \ge H$$
   * Derive the new CIDR prefix length:
     $$\text{Prefix} = /(32 - h)$$
   * Derive the total block size (increment):
     $$\text{Block Size} = 2^h$$

3. **Verify Boundary Alignment Rule:**
   * Every subnet's Network ID **must** be an exact multiple of its block size ($2^h$). For example, a `/27` block (size 32) can only start at `.0`, `.32`, `.64`, `.96`, `.128`, `.160`, `.192`, or `.224`.

4. **Generate the Top 3 Non-Overlapping Combinations (Problems a–f):**
   * **Combination 1 (Contiguous Low):** Start at the very beginning of the parent network and pack subnets back-to-back without gaps.
   * **Combination 2 (Alternate Aligned Block):** Shift the smallest subnet to the next valid aligned block boundary.
   * **Combination 3 (High / Shifted Block Order):** Place the largest subnet in the upper half of the parent block (or swap the aligned positions of the two smaller subnets).

### Worked Reference Solutions (Problems a–f)

* **(a) Parent Network `192.168.1.0/24` — Requirements: `100`, `25`, `6` hosts**
  * Sizes needed: `100` $\rightarrow /25$ (size 128), `25` $\rightarrow /27$ (size 32), `6` $\rightarrow /29$ (size 8).
  * **Combination 1:** `192.168.1.0/25`, `192.168.1.128/27`, `192.168.1.160/29`
  * **Combination 2:** `192.168.1.0/25`, `192.168.1.128/27`, `192.168.1.168/29`
  * **Combination 3:** `192.168.1.128/25`, `192.168.1.0/27`, `192.168.1.32/29`

* **(b) Parent Network `150.210.0.0/16` — Requirements: `2000`, `500`, `100` hosts**
  * Sizes needed: `2000` $\rightarrow /21$ (size 2048 = 8 in 3rd octet), `500` $\rightarrow /23$ (size 512 = 2 in 3rd octet), `100` $\rightarrow /25$ (size 128).
  * **Combination 1:** `150.210.0.0/21`, `150.210.8.0/23`, `150.210.10.0/25`
  * **Combination 2:** `150.210.0.0/21`, `150.210.8.0/23`, `150.210.10.128/25`
  * **Combination 3:** `150.210.0.0/21`, `150.210.10.0/23`, `150.210.8.0/25`

* **(c) Parent Network `125.0.0.0/8` — Requirements: `1000`, `200`, `100` hosts**
  * Sizes needed: `1000` $\rightarrow /22$ (size 1024 = 4 in 3rd octet), `200` $\rightarrow /24$ (size 256 = 1 in 3rd octet), `100` $\rightarrow /25$ (size 128).
  * **Combination 1:** `125.0.0.0/22`, `125.0.4.0/24`, `125.0.5.0/25`
  * **Combination 2:** `125.0.0.0/22`, `125.0.4.0/24`, `125.0.5.128/25`
  * **Combination 3:** `125.0.0.0/22`, `125.0.5.0/24`, `125.0.4.0/25`

* **(d) Parent Network `217.84.19.0/24` — Requirements: `30`, `10`, `2` hosts**
  * Sizes needed: `30` $\rightarrow /27$ (size 32), `10` $\rightarrow /28$ (size 16), `2` $\rightarrow /30$ (size 4).
  * **Combination 1:** `217.84.19.0/27`, `217.84.19.32/28`, `217.84.19.48/30`
  * **Combination 2:** `217.84.19.0/27`, `217.84.19.32/28`, `217.84.19.52/30`
  * **Combination 3:** `217.84.19.0/27`, `217.84.19.48/28`, `217.84.19.32/30`

* **(e) Parent Network `180.32.64.0/23` — Requirements: `120`, `50`, `10` hosts**
  * Sizes needed: `120` $\rightarrow /25$ (size 128), `50` $\rightarrow /26$ (size 64), `10` $\rightarrow /28$ (size 16).
  * **Combination 1:** `180.32.64.0/25`, `180.32.64.128/26`, `180.32.64.192/28`
  * **Combination 2:** `180.32.64.0/25`, `180.32.64.128/26`, `180.32.64.208/28`
  * **Combination 3:** `180.32.64.128/25`, `180.32.64.0/26`, `180.32.64.64/28`

* **(f) Parent Network `152.227.160.0/21` — Requirements: `500`, `80`, `5` hosts**
  * Sizes needed: `500` $\rightarrow /23$ (size 512 = 2 in 3rd octet), `80` $\rightarrow /25$ (size 128), `5` $\rightarrow /29$ (size 8).
  * **Combination 1:** `152.227.160.0/23`, `152.227.162.0/25`, `152.227.162.128/29`
  * **Combination 2:** `152.227.160.0/23`, `152.227.162.0/25`, `152.227.162.136/29`
  * **Combination 3:** `152.227.160.0/23`, `152.227.162.128/25`, `152.227.162.0/29`