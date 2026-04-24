### Tasks: 
1. AD security group: linux-admins (sudo to root on one of the linux systems) 
2. GPO wallpaper (w1,w2,mgmt1) 
3. domain group policy: RDP between w1,w2 
4. profiles and shares on DFS 

# Prepare an OU, User, & Workstation:
> Before we get into configuring a Group Policy Object (GPO) within Active Directory (AD), we need to create an Organizational Unit (OU). 
 
1. On mgmt02-forbid open **Server Manager**.
2. Navigate to **Tools** and select **Active Directory Users and Computers**.
3. Right-click on **forbid.local**, select **New**, then choose **Organizational Unit**.
4. Name your OU "Forbidden", check **Protect unit from accidental deletion**, then click **Ok**.
5. Move mgmt01-forbid, w01-forbid, w02-forbid, and an admin user to the Forbidden OU.

***
<img width="464" height="297" alt="image" src="https://github.com/user-attachments/assets/d78f873d-a7a8-4011-8105-3856e67c7512" />

***

# Creating a Security Group: linux-admins
## Creating the Group: 
1. Right-click on the new Forbidden OU and select **New** > **Group**.
2. Configure the Security Group to have the following elements: 
* Group Name: 
  * linux-admins
* Group Scope: 
  * Global
* Group Type: 
  * Security
3. Click **Ok** to save the group. 

***
<img width="609" height="216" alt="image" src="https://github.com/user-attachments/assets/8bae70c8-3dc7-40c7-8b36-982e8ad202e9" />

***

## Adding users to the group: 
1. Right-click on linux-admins and select **Properties**.
2. Go to the **Members** tab and click **Add**. 
3. Search for the users you want to grant access to the linux-admin group and click **Ok**. 

***
<img width="401" height="211" alt="image" src="https://github.com/user-attachments/assets/00672cfe-cc3b-4410-a020-1443d08a426d" />

***

## Granting permissions on a Linux system (dhcp01-forbid): 
1. Edit the sudoers file to have the following lines:
  * `sudoedit /etc/sudoers`
    * _%linux-admins@forbidden.local ALL=(ALL:ALL) ALL_

***
<img width="398" height="167" alt="image" src="https://github.com/user-attachments/assets/08c3312a-507d-4cee-a319-bedbebcd0265" />

***

# Domain Group Policy: RDP between w1,w2
## Creating RDP Group Policy: 
1. Open **Server Manager** and navigate to **Tools** > **Group Policy Management**.
2. Right-click **Group Policy Objects** and select **New**. 
3. Name the new GPO _Enable Remote Desktop_ and click **Ok**. 

***
<img width="416" height="137" alt="image" src="https://github.com/user-attachments/assets/82ba3e82-91c9-4669-9958-e32219490ccd" />

***

## Enabling Remote Desktop: 
1. Right-click the new GPO and select **Edit** to open **Group Policy Management Editor**. 
2. Navigate to **Computer Configuration** > **Policies** > **Administrative Templates** > **Windows Components** > **Remote Desktop Services** > **Remote Desktop Session Host** > **Connections**.
3. Double-click **Allow users to connect remotely by using Remote Desktop Services**, select **Enabled**, **Apply**, then **Ok**.
4. Under the same **Remote Desktop Session Host folder**, select **Security**, double-click on **Require user authentication for remote connections by using network level authentication**, select **Enabled**, and **Ok**. 

***
<img width="374" height="112" alt="image" src="https://github.com/user-attachments/assets/96e62e3d-2a3a-4e40-8887-f0ef82d5f9af" />

***
<img width="371" height="146" alt="image" src="https://github.com/user-attachments/assets/acefa3f3-c248-4935-8285-17db91b15358" />

***

## Configuring Firewall Rules: 
1. Still in the **Group Policy Management Editor**, navigate to **Computer Configurations** > **Policies** > **Windows Settings** > **Security Settings** > **Windows Defender Firewall with Advanced Security** > W**indows Defender Firewall with Advanced Security** > **Inbound Rules**.
2. Right-click on **Inbound Rules** and select **New Rule**.
3. In the **New Inbound Rule Wizard**...
  * Select **Predefined**, click the dropdown menu, select **Remote Desktop**, then click **Next**.
  * Predefined rules should already be set up properly, click **Next**.
  * Select **Allow the Connection**, then **Finish**. 

***
<img width="298" height="83" alt="image" src="https://github.com/user-attachments/assets/7860556d-b31c-4a09-8e5f-3e51b4c30785" />

***
<img width="589" height="186" alt="image" src="https://github.com/user-attachments/assets/1fa0237a-077b-45a8-b1fe-ee313fe18d4f" />

***

## Apply the GPO to the Forbidden OU: 
1. Take your Enable Remote Desktop GPO and drag it to the forbidden OU, then select yes to link it to the OU
2. Open up CMD and force a refresh for group policy
  * `gpupdate /force`
3. Navigate to your Windows Firewall via the Start menu and go to your inbound rules.
4. Ensure Remote Desktop - User Mode is set to enabled and that it has a green tick next to it so there won't be any firewall issues.

***
<img width="356" height="164" alt="image" src="https://github.com/user-attachments/assets/1ab0eb84-54b2-4d63-a9c6-0832876c3cc7" />

***

# GPO wallpaper
## Creating the File Share: 
1. In **Server Manager**, navigate to **File and Storage Services** > **Shares**, then right-clicked **New Share**.
2. In the Wizard, choose **smb share quick**. 
3. Pick dc01-forbid as your server.
4. Name the share **wallpaper_gpo**.
5. Leave the rest as defaults and create the new share. 

***
<img width="414" height="242" alt="image" src="https://github.com/user-attachments/assets/cd2e8633-25b0-4c57-aba5-33e9f094a7db" />

***

## Save Image to New Share: 
1. Download your corporate image to your computer. 
2. Copy the image in File Explorer. 
3. Go to your Share and paste it. 

***
<img width="348" height="274" alt="image" src="https://github.com/user-attachments/assets/6c1dcdcc-b90b-45e8-940b-e343f8d1b72b" />

***

## Creating the Policy: 
1. In **Server Manager**, navigate to **Tools**, and select **Group Policy Management**.
2. Right-click on the Forbidden OU and select **Create a GPO in this domain, and Link it here**.
3. Name the GPO Wallpaper Policy. 

***
<img width="304" height="146" alt="image" src="https://github.com/user-attachments/assets/34245b20-063e-4efd-8ab0-01b01de75cdb" />

***

## Configuring the Policy: 
1. Right-click on **Wallpaper Policy**, select **Edit**, and navigate to **User Configuration** > **Administrative Templates** > **Desktop** > **Desktop**.
2. Double-click on **Desktop Wallpaper**, set it to **Enabled**, set the Wallpaper Style to **Fill**, and then specify the path to the wallpaper image. 

***
<img width="362" height="341" alt="image" src="https://github.com/user-attachments/assets/9ae7090b-3d58-4d13-8355-74ad096b37c4" />

***

## Loopback Policy: 
1. Right-click on the wallpaper GPO to open **GPO Management Editor**. 
2. Navigate to **Computer Configuration** > **Policies** > **Administrative Templates** > **System** > **Group Policy** and double-click **Configure user Group Policy Loopback Processing Mode**
3. Set it to **Enabled**, and switch the mode to **Merge**. 

***
<img width="325" height="252" alt="image" src="https://github.com/user-attachments/assets/7aa97dcd-f812-439f-9e3e-29c59bf6b58f" />

***


## Applying the Policy: 
1. On mgmt01-forbid, w01-forbid, and w02-forbid, update group policy and check that it worked by running the following commands: 
  * `gpupdate /force`
  * `gpresult /r`
2. If the group policy wallpaper showed up in the results, log off and log back in. You should now see the new wallpaper on all three devices. 



# Profiles and shares on DFS
## Creating the Namespace: 
1. In **Server Manager**, navigate to **Manage** > **Add Roles and Features** to open the wizard: 
  * Installation Type: Role-based
  * Server Selection: dfs01
  * Server Roles: File and Storage Services > File and ISCI Services > Check the **DFS Namespaces** and click **Add Features**. 
  * Click through and **Install**. 
1-5. The second Role didn't download for us so we installed Via PowerShell: 
  * `GRAB THE POWERSHELL COMMAND`
2. Go to Tools, open **DFS Management**, select and right-click **Namespaces**, and choose **New Namespace**. 
3. In the Namespace Wizard, choose the following options: 
  * Server: dfs01-forbid
  * Name: dfs
    * Click **Edit Settings**
      * Make note of the root dir
  * Namespace Type: Domain-based
  * Click Create and Close
4. Go to the properties of the Namespace, get the root dir, use Windows + R to open Windows Run and paste the dir. 

***
<img width="577" height="165" alt="image" src="https://github.com/user-attachments/assets/c76c7327-4efe-4e12-b04d-c7031d6b4053" />

<img width="445" height="193" alt="image" src="https://github.com/user-attachments/assets/68f61807-55ea-470e-a480-f5f31014630e" />

***



## Link Folders to the Namespace: 
1. Right-click on your newly created Namespace and click **New Folder**. 
2. Name the new folder Cool Pics IG, click **Add**, and browse to Cool Pics IG folder in the share, then click **Ok**. 

***
<img width="390" height="229" alt="image" src="https://github.com/user-attachments/assets/c614a086-ca2c-40d4-95a4-ce1fa8e5190c" />

***

## Creating Mapped Drive

***
<img width="411" height="469" alt="image" src="https://github.com/user-attachments/assets/96cad180-c492-4923-aac9-04ba8aabc533" />

***


## Creating the GPO: 
1. In **Server Manager**, navigate to **Tools**, and select **Group Policy Management**.
2. Right-click on the Forbidden OU, and select **Create a GPO in this domain, and Link it here...**.
3. Name the new GPO DFS Share.

***
<img width="239" height="141" alt="image" src="https://github.com/user-attachments/assets/76f69c34-3f1d-4295-aa4c-8df935dcff47" />

***

## Configuring the Policy: 
1. Right-click on the DFS Share GPO and select **Edit**. 
2. Navigate to **User Configuration** > **Policies** > **Windows Settings** > **Folder Redirection**, right-click **Documents** and select **Properties**. 
3. Under the **Target** tab, select the following: 
  * Setting: Select **Basic - Redirect everyone’s folder to the same location**.
  * Target folder location: Choose **Create a folder for each user under the root path**.
  * Root Path: Enter the DFS path: **C:\Users\**.
4. Under the **Setting** tab, select the following:
  * Uncheck "Grant the user exclusive rights" (optional, but helps with backup visibility).
  * Check "Move the contents of Documents to the new location" (This will migrate their current files to the DFS share).
  * Check "Leave the folder in the new location when policy is removed".
5. Click **Ok** to apply settings. 

***
<img width="402" height="452" alt="image" src="https://github.com/user-attachments/assets/d89c6f52-4ef0-43cf-b998-b3620a73d75f" />

***
<img width="405" height="456" alt="image" src="https://github.com/user-attachments/assets/060415be-521f-472f-b848-d762a2375457" />

***

## Configure Roaming Profiles: 
1. In GPO Editor, navigate to **Computer Configuration** > **Policies** > **Administrative Templates** > **System** > **User Profiles**
2. Double-click **Set roaming profile path for all users logging onto this computer**.
  * Set it to Enabled.
  * Enter the DFS path: \\forbidden.com\DFS\Profiles\%joe.eastman-adm% 

***
<img width="329" height="275" alt="image" src="https://github.com/user-attachments/assets/acab7cf2-58f9-49ba-aba0-b4e3e08b51d0" />

***

## Apply the GPO to Specific Users: 
1. Select the GPO in Group Policy Management
2. Under **Security Filtering**, remove **Authenticated Users** and add the group dfs_users. 

***
PIc
***

## Apply the GPO:
1. Run the following commands on w01-forbid and w02-forbid.
  * `gpupdate /force`
  * `gpresult /r`

2. Log in with a user in the dfs_users group.
3. Verify that documents are saved in the DFS share by right-clicking the **Document** folder, going to **Properties**, and checking the **Location** tab

***
PIc
***

# Sources: 
  * Wallpaper GPO
    * https://learn.microsoft.com/en-us/answers/questions/2186101/how-to-apply-different-wallpapers-for-different-us
    * https://www.prajwaldesai.com/deploy-desktop-background-wallpaper-using-group-policy/
  * RDP
    * https://learn.microsoft.com/en-us/answers/questions/1659509/group-policy-enable-remote-desktop-on-pcs-select-a

