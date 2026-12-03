# Practical 02: Adding and Managing User Profiles & OS Permissions

**Course:** M.Tech Cyber Security — Module I: Networks & Security (Course Code: MBA101)

## Aim

To create, modify, and manage local user profiles/groups and configure file and directory access permissions in Windows and Linux operating systems.

## Prerequisites & Tools Used

* Windows 10/11 or Linux OS (Ubuntu/RHEL)
* Command Prompt / Linux Terminal with Administrative / `sudo` privileges

## Step-by-Step Execution

### Part A: Windows Execution

1. **Open Elevated Command Prompt:**
   * Right-click Start Menu $\rightarrow$ **Terminal (Admin)** or **Command Prompt (Admin)**.

2. **Create a Local User Account:**
   * Execute:
     ```cmd
     net user student1 LabPass@123 /add
     ```
   * Verify output says: `The command completed successfully.`

3. **Verify Group Membership:**
   * Execute:
     ```cmd
     net localgroup Users student1 /add
     ```
   * *Note:* Windows automatically adds new local users to the `Users` group, so seeing `System error 1378: The specified account name is already a member of the group` confirms successful group membership.

4. **Assign Folder Permissions (ACLs):**
   * Create a test folder `C:\LabFolder`, right-click it $\rightarrow$ **Properties** $\rightarrow$ **Security** tab $\rightarrow$ **Edit** $\rightarrow$ **Add** `student1` and configure Read/Write permissions.

### Part B: Linux Execution (Optional / Dual-OS Verification)

1. **Create User & Assign Sudo Privileges:**
   ```bash
   sudo adduser student1
   sudo usermod -aG sudo student1
   ```

2. **Create Directory & Set Permissions/Ownership:**
   ```bash
   mkdir /tmp/lab_dir
   chmod 755 /tmp/lab_dir
   sudo chown student1:student1 /tmp/lab_dir
   ls -ld /tmp/lab_dir
   ```