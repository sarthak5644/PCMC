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





###############################################################
Step 1: Open CMD as Administrator
1. Press Win + X.
2. Select Terminal (Admin).
3. Click Yes when the UAC prompt appears.
4. Make sure the terminal is running as Administrator.
Step 2: Create the student account

Execute:
net user student1 LabPass@123 /add

Expected output:
The command completed successfully.

Step 3: Verify the account
net user student1

You should see account information, including username and local group memberships.

Step 4: Verify Users group membership
net localgroup Users

Check whether student1 appears in the list.

If it doesn't, execute:
net localgroup Users student1 /add

Step 5: Create a test folder
mkdir C:\LabFolder

Step 6: Assign folder permissions using CMD
Instead of using the GUI, you can use icacls:
icacls C:\LabFolder /grant student1:(OI)(CI)M


This grants Modify permissions, including permissions inherited by files and subdirectories.

Verify:
icacls C:\LabFolder


Step 7: Test user account
You can switch to the newly created account:
runas /user:student1 cmd


Enter the password when prompted.

Expected practical results
Practical task	Expected result
Create user	Successful
Verify user	student1 displayed
Verify group	Users membership confirmed
Create folder	C:\LabFolder created
Assign permissions	Modify permission granted
Verify ACL	student1 displayed

Practical 02
 Important: Do not give the student account Administrator privileges for this exercise. A standard user account is sufficient to demonstrate Windows user and permission management.

First, try opening CMD as Administrator and run this command:
net user student1 LabPass@123 /add


If it still fails, share the output and I'll help troubleshoot it.

   
