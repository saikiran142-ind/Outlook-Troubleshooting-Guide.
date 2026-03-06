# *💌 Outlook-Troubleshooting-Guide.*
This document outlines common Microsoft Outlook issues encountered in IT Support and provides step-by-step solutions to resolve them.

## *Outlook Profile Recreation*
**Issue:** Use this when a user's profile is corrupted, emails are not syncing, or Outlook fails to open.
1. Close Outlook.
2. Open Control Panel and select Mail (Microsoft Outlook).

   <img width="419" height="280" alt="image" src="https://github.com/user-attachments/assets/8c5e1640-c2e1-49a6-90b8-2c9d7d425b33" />
      
4. Click on the Show Profiles button.
   
   <img width="327" height="403" alt="image" src="https://github.com/user-attachments/assets/5a772158-42c3-4c6a-b31b-f83cd78212f3" />

6. Select the existing (corrupted) profile and click Remove.
7. Click Add, enter a new profile name, and follow the setup wizard to re-configure the email account.

##  *Opening Outlook in Safe Mode*
**Issue:** Use this if Outlook crashes on startup, which is often caused by faulty third-party Add-ins.

### Solution:
1. Press Windows + R to open the Run dialog.
2. Type outlook.exe /safe and press Enter.
3. If Outlook opens successfully in Safe Mode, navigate to File > Options > Add-ins.
4. Select COM Add-ins from the dropdown, click Go, and disable unnecessary add-ins to identify the culprit.

## *Fixing Slow Performance (OST File Management)*
**Issue:** Outlook hangs or takes a long time to load folders.

### Solution:

**1.Check Data File Path:** Browse to " %localappdata%\Microsoft\Outlook".

**2.File Size Issue:** If the **.ost** file exceeds 50GB, performance will degrade significantly.

**Solution:** Advise the user to Archive old emails or reduce the "Mail to keep offline" slider in Account Settings.

## Quick Fix Commands (Run Dialog)

| Command | Purpose |
| :--- | :--- |
| outlook /cleanviews | Restores default views (useful if folders look "weird"). |
| outlook /resetnavpane | Clears and regenerates the Navigation Pane for the current profile. |
| outlook /cleanreminders | Clears and regenerates calendar reminders. |

# *Advanced Outlook Troubleshooting*

## *Outlook Stuck on "Processing" or "Loading Profile*
**Issue:** Outlook hangs on the splash screen and refuses to open.

### Solution 1:
Open Task Manager (Ctrl+Shift+Esc), end all "Microsoft Outlook" processes, and restart the application.
### Solution 2:
Use the command outlook.exe /resetnavpane in the Run dialog to clear the navigation pane settings which often cause hangs.
       
 ## *Password Prompt Loop*
**Issue:** Outlook repeatedly asks for the user's password even if the correct one is entered.

### Solution 1: 

1. Close Outlook and all Office apps.
2. Open Control Panel > Credential Manager.


<img width="617" height="173" alt="image" src="https://github.com/user-attachments/assets/00d70478-c68b-41c1-858b-95eb7c639a2f" />

4. Under Windows Credentials, remove all stored credentials related to "MicrosoftOffice16" or "Outlook".

   <img width="556" height="150" alt="image" src="https://github.com/user-attachments/assets/04de5523-1268-4097-a1b7-b33eedf254f0" />

6. Restart Outlook and sign in again to create a fresh credential token.
   
### Solution 2:

**Step1:**
1. Close the Outlook application.
2. Open Google Chrome and log in to your Gmail account.
3. Click on your Profile Icon (top right) and select Manage your Google Account.
4. Navigate to the Security tab on the left-hand menu.
5. Ensure 2-Step Verification is turned ON. (Note: App Passwords are only available if 2SV is active).

   <img width="927" height="661" alt="image" src="https://github.com/user-attachments/assets/a3f55f1a-adce-4ab3-9edc-b5ff6b19a525" />

7. Click on 2-Step Verification, scroll to the bottom, and select App passwords.

   <img width="843" height="199" alt="image" src="https://github.com/user-attachments/assets/e4b7d28e-d001-429b-91cd-cba070f7ba08" />

9. In the App name field, type a custom name (e.g., "Outlook Desktop") and click Create.

    <img width="632" height="286" alt="image" src="https://github.com/user-attachments/assets/f51a21bb-3027-4e75-81cd-458496c6d81a" />

11. A window will appear with a 16-character password (e.g., abcd efgh ijkl mnop). Copy this password and save it temporarily.
   
**Step2:**  
1. Update Outlook Settings
2. Open Outlook.
3. When the password prompt appears, do not enter your regular Gmail password.
4. Paste the 16-character App Password you copied in the previous step.
5. Check the box for "Remember my password" and click OK.
6. Outlook will now sync with Gmail successfully.
            
## *Outlook Search Not Working (Indexing Issue)*
**Issue:** Users cannot find specific emails even when they exist in the folder.

### Solution:
1. Go to File > Options > Search.

   <img width="820" height="316" alt="image" src="https://github.com/user-attachments/assets/9229098b-2aeb-4fab-93f2-316317a73265" />

3. Click Indexing Options > Advanced.

   <img width="450" height="355" alt="image" src="https://github.com/user-attachments/assets/05bcd363-6951-4608-b8f9-6ebdfa104c66" />

5. Click the Rebuild button. #Note: This may take some time depending on the mailbox size.
   
## *Mailbox Full / Quota Exceeded*
**Issue:** User is unable to send or receive emails because the storage limit is reached.

### *Solution:*
1. Advise the user to empty the Deleted Items and Junk Email folders.
2. Use Cleanup Tools (File > Tools > Mailbox Cleanup) to find large items.
3. If the license allows, enable Online Archiving to move older emails to the cloud.
   
## *Shared Mailbox Issues*
**Issue:** A shared mailbox the user has permissions for is missing or not updating.

### Solution:
1. Go to File > Account Settings > Account Settings.
2. Select the account > click Change > More Settings > Advanced.
3. Uncheck "Download Shared Folders", restart Outlook, then re-check it. This forces a fresh sync of the shared data.

   
| Advanced Issue | Common Fix / Solution |
| :--- | :--- |
| **Not Responding / Freezing** | Disable "Hardware Graphics Acceleration" in Options > Advanced. |
| **Missing Folders** | Go to View Tab > Click "Reset View" or run `outlook /cleanviews`. |
| **Rules Not Working** | Use `outlook /cleanserverrules` to reset server-side rules. |
| **Signature Crash** | Clear files in `%appdata%\Microsoft\Signatures` folder. |
| **Email Stuck in Outbox** | Set Outlook to "Work Offline", delete the stuck mail, then go back Online. |

---

##  Outlook Error Codes & Quick Fix Reference

 You will often encounter specific error codes. Use this table to quickly identify the root cause and resolve the issue.


| Error Code | Potential Cause | Recommended Solution |
| :--- | :--- | :--- |
| **0x8004010F** | Outlook Data File (.OST) cannot be accessed. | Create a **New Outlook Profile** via Control Panel. |
| **0x800CCC0E** | Cannot connect to the mail server (IMAP/SMTP). | Verify **Server Port Numbers** (993 for IMAP, 465 for SMTP). |
| **0x8004210B** | Operation timed out while sending emails. | Increase **Server Timeouts** in Advanced Account Settings. |
| **0x8004060C** | Mailbox/Data file has reached maximum size. | **Archive** old emails or empty the 'Deleted Items' folder. |
| **0x800CCC0F** | Connection to the server was interrupted. | Check Internet/VPN or temporarily disable **Antivirus/Firewall**. |
| **0x80040115** | Connection to Microsoft Exchange is unavailable. | Run `ipconfig /flushdns` in CMD and check VPN status. |
| **0x800CCC13** | Cannot connect to the network after Windows update. | Run `sfc /scannow` in Command Prompt (Admin) to fix system files. |

---

## Detailed Step-by-Step Fixes for Outlook Errors

If the basic troubleshooting doesn't work, follow these specific steps based on the Error Code encountered.

### 1. Error 0x8004010F (OST File Access Issue)
*This usually occurs when the Outlook profile is corrupted or the data file is moved.*
1. Close Outlook.
2. Open Control Panel > Mail (Microsoft Outlook).
3. Click Show Profiles > Click Add to create a new profile name.
4. Enter the user's name and email address to configure the account.
5. Once finished, select "Always use this profile" and choose the newly created profile.
6. Restart Outlook and wait for the mailbox to sync.

### 2. Error 0x800CCC0E (Connection to Server Failed)
*Commonly seen in IMAP/SMTP accounts like Gmail or Yahoo.*
1. In Outlook, go to File > Account Settings > Account Settings.
2. Select the email account and click Change > More Settings.
3. Navigate to the Advanced tab.
4. Set Incoming server (IMAP) port to 993 (Use SSL/TLS).
5. Set Outgoing server (SMTP) port to 465 or 587 (Use SSL/TLS or STARTTLS).
6. Click OK and run Test Account Settings.

### 3. Error 0x8004060C (Mailbox Full)
*The PST/OST data file has reached its maximum storage limit.*
1. Go to File > Tools > Mailbox Cleanup.
2. Click View Mailbox Size to identify which folders are consuming the most space.
3. Empty the Deleted Items and Junk Email folders.
4. Go to File > Account Settings > Data Files tab. 
5. Select the file and click Settings > Advanced > Outlook Data File Settings > Compact Now to reclaim space.

### 4. Error 0x80040115 (Exchange Connection Unavailable)
*Common when working remotely or using a VPN.*
1. Close Outlook completely.
2. Open Command Prompt (CMD) as an Administrator.
3. Type `ipconfig /flushdns` and press Enter.
4. Ensure the VPN is connected and stable.
5. Try to ping the mail server (e.g., `ping ://office365.com`) to check connectivity.
6. Restart Outlook.

### 5. Error 0x800CCC13 (Post-Windows Update Issue)
*System files often get corrupted after a major Windows update.*
1. Close Outlook.
2. Open Command Prompt (CMD) as an Administrator.
3. Type `sfc /scannow` and press Enter.
4. Wait for the system scan to reach 100% and fix any corrupted files.
5. Restart the computer and then launch Outlook.





