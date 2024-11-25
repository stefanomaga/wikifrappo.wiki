# RESOUCES

## MAC Address

How to locate Wired (Ethernet) MAC Address:
1. From the desktop, click the **Microsoft icon** in the bottom left-hand corner.
2. Click the **settings** gear icon from the start menu.
3. In the Windows Settings, Click the **Network & Internet** tile.
4. On the Status section, click the View hardware and connection properties link at the bottom of the page.
5. Under the **Properties** section, locate the Ethernet connection and the MAC Address is listed next to **Physical address (MAC)**.

## Graphics Card

What graphics card do I have?
Here’s how to find out info on what graphics card you have:
1. In the desktop search bar, start typing **Device Manager** and select it when the option appears.
2. Click the arrow next to **Display adapters** and the name and model of your GPU will appear right below.

> If you double-click the name of the card, you can view device properties, inspect the details of your driver, and identify any driver updates available.

**OR**

[How To Check Your Graphics Card on Windows 10](https://www.youtube.com/watch?v=ojtVLV-dtWM)

## CPU

Find Your CPU in the Control Panel

Windows 10 and Windows 11 users can also find this information in the Control Panel, but it now open the "About" page in the Settings app. Even so, here is how it works. 
1. Head to **Control Panel** > System and Security > **System** to open it. 
> You can also press Windows+Pause on your keyboard to instantly open this window.
2. Your computer's CPU model and speed are displayed to the right of **"Processor"** under the System heading.

## Device Name

Find your computer name in Windows 10

1. Open the **Control Panel**.
2. Click System and Security > **System**.
3. On the View basic information about your computer page, see the Full computer name under the section Computer name or **Device name**, domain, and workgroup settings.

## Disk Size

Checking Hard Disc Storage on Different Devices
1. On Windows, open **“Settings”** in the Start menu, then navigate to **“System”**.
2. Click the **“Storage”** tab to review your hard drive’s space usage.

## SSD

1. Select the search bar at the bottom of the screen.
2. Type defrag.
3. Click **Defragment and Optimize Drives**.
4. Check what's listed under **Media type** for your hard drive to determine if it's a solid-state drive (SSD) or a hard disk drive (HDD).

**OR**

**Using Windows PowerShell**

1. **Open the Windows Search bar.** Click the magnifying glass located on the left-hand side of your toolbar.
2. **Type** `PowerShell`. Select **Windows PowerShell** from the given results.
3. **Type** `Get-PhysicalDisk`. This will pull up a chart displaying the physical disk drives installed on your PC.
4. **Find your drive type under "MediaType".** The **MediaType** column will read either **HDD** or **SSD** for each of your hard drives.

[How to Check if a Hard Drive is an SSD or HDD on a Windows PC](https://www.wikihow.com/Check-if-a-Hard-Drive-Is-SSD-or-HDD-on-Windows)

## Manufacturer

1. Open the **Start **menu by click the Windows logo in the corner of your screen, or by pressing the Windows key on your keyboard. 
2. With the Start menu open, start typing "System Information" - as you type, your computer will automatically start searching.
3. Click on the search result **"System Information"**
4. Inside the System Information window, select **System Summary**. 
5. You will then see information listed for OS Name, Version, **System Manufacturer** and System Model.

# NETWORK

## Private NW Visibility

1. Enable network sharing and discovery
> Please check in the Control Panel to see if network sharing and discovery is turned on. 
*  "Win" logo key + "Q", open the search box, type "Control", enter to open **"Control Panel"** **(View by Category)** > **"Network and Internet"** > **"Network and sharing Center"** > **"Change advanced sharing settings"**, enable **"Turn on network discovery"** and **"Turn on file and printer sharing"**.

2. Change the network type

* You may **set your network to private** so that devices under the LAN can discover each other and there will be no network isolation. 

> Private network. Use this for networks you trust, such as a network at home or work. When a network is set to private, your PC is discoverable to other devices on the network, and you can use your PC for file and printer sharing.

> Public network. Use this for networks you connect to when you’re out and about, such as a Wi-Fi network at a coffee shop. Your PC will be hidden from other devices on the network, and you can’t use your PC for file and printer sharing.

3. Enable relative features and allows it through the system firewall.

* Win + R to open "Run", type **"Optionalfeatures"** and press Enter, check all the contents of **"SMB 1.0 / CIFS File Sharing Support"** in the "Windows Features" interface, then **"OK"**. **Restart** the system.

## Enter Network Credentials

[✨How to Fix "Enter Network Credentials" Error File Sharing in Windows 11, 10, 8.1➡️ Easy Solution🔥](https://www.youtube.com/watch?v=LX_0ENANp8k)

## Network Level Authentication

> This guide describes how to disable **Network Level Authentication** on various versions Windows Server with or without RD Session Host Role.
> **Windows 10 or Windows Server 2016 and Windows 8 or Windows Server 2012 without RD Session Host Role**
> **Note:** These steps do not apply to Windows Server 2012 and 2016 with the RD Session host role.

1. Open the **Control Panel**. 
2. Ensure that the control panel is showing items by **Category**. 
3. Click on **System and Security** and under System click on **Allow remote access**.
4. Under the **Remote Desktop** group un-tick the checkbox **Allow connections only from computers running Remote Desktop with Network Level Authentication (recommended)**.
5. Click **OK**.

[Turning Off Network Level Authentication (NLA)](https://kb.parallels.com/en/123661)

## Shared Folder - Security Policies

[(Solved) You Can't Access This Shared Folder Because Your Organization's Security Policies Block Unauthenticated Guest Access.](https://www.youtube.com/watch?v=vyatMj1Z2NQ)

## Rai Drive

![image](https://github.com/user-attachments/assets/e84bac68-4468-47aa-a921-6cfd071c431c)

# OPERATING SYSTEM 

## Factory Reset - Win11

To factory reset Windows 11 without an admin password using the Windows Recovery Environment:
1. Turn on your PC and wait for the login screen to appear. In  the bottom right corner, click on the **Power** options. It will show the **Restart** and **Shutdown** options. Don't click either just yet.
2. Press and hold the **Shift key** on your keyboard and click the **Restart** button. If required, click on **Restart Anyway** to force restart your PC. Release the **Shift** key when you see the **"please wait"** screen.
3. Your PC will now restart and enter the Windows Recovery Environment.
4. In the **Choose an option** screen, click on the **Troubleshoot** option.
5. In the Troubleshoot screen, click on **Reset this PC**.
6. In the Reset this PC screen, you will be presented with two options. The **Keep my files** option will remove all the third-party apps and settings from your PC, but keep your personal files such as documents, media, etc. If you want to remove everything, then select **Remove everything**.
7. Next, you will be presented with two options again to reinstall Windows. If you select **Cloud Download**, Windows will first download the required operating system files and then perform a reinstall. In comparison, **Local Reinstall** will use the existing system files from the device to reinstall Windows.
8. To speed up the process, select **Local reinstall**. If that does not work, you can use the Cloud download option.
9. In the **Are you ready to reset this device** screen, click on the Reset button to confirm the action and start the reset process.

> During the process, Windows will first reset your device to remove all the data, unless you have selected the Keep my files option, and then reinstall the operating system. It may take a while to complete the process, so leave your device idle and connected to the power outlet.

> If the reset process fails and requests additional system files, use the Cloud download option to perform a reset and try again. This often happens if your existing Windows installation is missing critical system files or corrupted

[How to Factory Reset Windows 11 Without the Admin Password](https://www.makeuseof.com/windows-11-factory-reset-without-admin-password/)

## Fresh Start - Windows 10

> Resetting your PC lets you perform a clean reinstallation and update of Windows while keeping your personal data and most Windows settings intact. 
> In some cases, a clean installation may improve your device's performance, security, browsing experience, and battery life. 

* To reset your PC, go to **Start**  > **Settings**  > **Update & Security**  > **Recovery**  > **Reset this PC** > **Get Started**. Then, select Keep my files, choose cloud or local, change your settings, and set **Restore preinstalled apps?** to **No**. 

> **Note:** If you don't see the option to **Restore preinstalled apps**, it means your PC doesn't have preinstalled apps configured.

1. In versions of Windows 10 prior to version 2004 this feature was called **Fresh Start** and to use it you'd select **Start**  > **Settings**  > **Update & security**  > **Windows Defender** > **Device performance & health**. 
2. Under **Fresh Start**, select **Additional info** > **Get Started**. 

> **Important:** Resetting your PC (or using **Fresh Start**) will remove most of your apps, including Microsoft Office, third-party anti-virus software, and desktop apps that came pre-installed on your device. You will not be able to recover removed apps, and will need to manually reinstall these apps. You may also lose your digital licenses and digital content associated with apps, which may impact your ability to use these apps or app-related content you paid for.

[Give your PC a Fresh Start](https://support.microsoft.com/en-us/windows/give-your-pc-a-fresh-start-0ef73740-b927-549b-b7c9-e6f2b48d275e#ID0EBD=Windows_10)

## Reset Workaround - Windows 10

As a workaround for this issue, do this:
1. Open an elevated command prompt. 
2. To do this, select **Start**, type **command prompt** or **cmd** in the **Search box**, right-click (or long-press) **Command Prompt**, and then select **Run as administrator**. 
3. If you are prompted for an administrator password or for a confirmation, type the password, or select **Allow**.
4. Type the following command, and then press **Enter**:

`dism /online /cleanup-image /restorehealth`

5. Once that's completed, reboot your system, and attempt to **Reset this PC** again.

["There was a problem when resetting your PC. No changes were made." error after attempting to Reset this PC](https://support.microsoft.com/en-us/topic/-there-was-a-problem-when-resetting-your-pc-no-changes-were-made-error-after-attempting-to-reset-this-pc-365f1c42-6928-63ed-dd84-bb264cdad5a8)

## File Explorer - Files Refresh 

Try resetting the folders and check if it helps.
1. Click the Start button, type **Folder Options** in the Start Search box and press Enter.
2. Click **View** tab.
3. Click **Reset** folders.
4. Click **Apply**, click OK.

If that doesn’t help, then create a new user account.
* To do this, please go to Control **Panel** -> **View by: Category** -> **Add or remove user accounts** -> **Create a new account**. 

[I have to keep pressing F5 (Refresh) when viewing my saved files](https://answers.microsoft.com/en-us/windows/forum/all/i-have-to-keep-pressing-f5-refresh-when-viewing-my/a89e44ac-bce6-4aa7-b333-26c0b870a133)

## File Explorer - Search Fix

![image](https://github.com/user-attachments/assets/fc3f0ef2-4681-4d06-9a80-38244be1dd54)

![image](https://github.com/user-attachments/assets/67ed9482-ff31-40f1-b3ce-df69848c3d51)

## Disk Cleanup

To delete temporary files:
1. In the search box on the taskbar, type **disk cleanup**, and select **Disk Cleanup** from the list of results.
2. Select the drive you want to clean up, and then select **OK**.
3. Under **Files to delete**, select the file types to get rid of. To get a description of the file type, select it.
4. Select **OK**.

If you need to free up more space, you can also delete system files:
1. In Disk Cleanup, select **Clean up system files**.
2. Select the file types to get rid of. To get a description of the file type, select it.
3. Select **OK**.

> **Note:** If you notice that the Temp folder fills up quickly after running Disk Cleanup, see **Low Disk Space error due to a full Temp folder**.

[Disk cleanup in Windows](https://support.microsoft.com/en-us/windows/disk-cleanup-in-windows-8a96ff42-5751-39ad-23d6-434b4d5b9a68)

## .NET

**Troubleshooting: Installing .NET Framework 3.5**
> When installing softwares like E-prime or BrainVision Analyzer, we are required to install .NET Framework 3.5 component. 
> Although the process is straightforward and sometimes we already have the component previously installed, it is possible that the installation causes an error (error code 0x800F081F), specially if your laboratory computer uses Windows 10. 

Here we show you how to solve this issue.

1. First, you can check if the component is already installed on your device. 
2. Go to Control Panel > Programs > Turn Windows features on or off, verify if .NET Framework 3.5 checkbox is selected and then proceed with the software installation.

> If the error persits, we will have to force the installation with the Windows command prompt (CMD). 
> Prior to this step, we need to have the .NET Framework installation package in our device, which you can typically find on the 'Components' folder of the software we are trying to install (if you can't find in, it is also available for **direct download on the Microsoft's website**). 
> For now, you can leave the installation package on your local disk folder (C:\).

Go to Start Menu and type 'cmd' and open it with administrator privileges. 
Copy the following command on the prompt and execute it:
`Dism.exe /online /enable-feature /featurename:NetFX3 /source:C:\ /LimitAccess`

[Troubleshooting: Installing .NET Framework 3.5](https://brainlatam.com/blog/troubleshooting-installing-net-framework-3-5-335#:~:text=Go%20to%20Control%20Panel%20%3E%20Programs,Windows%20command%20prompt%20(CMD).)

## EXOCAD

**C:\Users\<USER>\AppData\Roaming\DentalDB\usersettings-db.xml**

FROM

    <?xml version="1.0"?>
    <ApplicationSettingsDB>
      <DataStoragePath>\\Qlab_nb\q-lab dental\CAD\1. Exocad Project\2. North Bridge\Exocad__HPC0003408</DataStoragePath>
    </ApplicationSettingsDB>

TO

    <?xml version="1.0"?>
    <ApplicationSettingsDB>
      <DataStoragePath>Y:\CAD\1. Exocad Project\2. North Bridge\Exocad__HPC0003408</DataStoragePath>
    </ApplicationSettingsDB>

## JDK

[How to Install Jenkins on Windows](https://www.youtube.com/watch?v=XuMrEDA8cAI)

## JENKINS

### Install

[How to Install Jenkins on Windows](https://www.youtube.com/watch?v=XuMrEDA8cAI)

### Pipeline

> The main cause looks like the `sh` step is not supported on the Windows. 
> You may use `bat` or install `Cygwin` for instance.

Nevertheless two solutions were proposed in the previous link, suggesting you to do the following steps :

1. Install **git-bash**
2. Ensure the Git\bin folder (i.e.: `C:\Program Files\Git\bin`) is in the global search path, in order for Jenkins to find sh.exe
3. Make nohup available for Jenkins, doing the following in git-bash (adapt your paths accordingly):

    * mklink "C:\Program Files\Git\bin\nohup.exe" "C:\Program Files\git\usr\bin\nohup.exe"
    * mklink "C:\Program Files\Git\bin\msys-2.0.dll" "C:\Program Files\git\usr\bin\msys-2.0.dll"
    * mklink "C:\Program Files\Git\bin\msys-iconv-2.dll" "C:\Program Files\git\usr\bin\msys-iconv-2.dll"
    * mklink "C:\Program Files\Git\bin\msys-intl-8.dll" "C:\Program Files\git\usr\bin\msys-intl-8.dll"

Depending on your installation you may have to use these paths :

* mklink "C:\Program Files\Git\cmd\nohup.exe" "C:\Program Files\git\usr\bin\nohup.exe"
* mklink "C:\Program Files\Git\cmd\msys-2.0.dll" "C:\Program Files\git\usr\bin\msys-2.0.dll"
* mklink "C:\Program Files\Git\cmd\msys-iconv-2.dll" "C:\Program Files\git\usr\bin\msys-iconv-2.dll"
* mklink "C:\Program Files\Git\cmd\msys-intl-8.dll" "C:\Program Files\git\usr\bin\msys-intl-8.dll"

[Jenkins pipeline sh fail with "cannot run program nohup" on windows](https://stackoverflow.com/questions/45140614/jenkins-pipeline-sh-fail-with-cannot-run-program-nohup-on-windows)

## REACT

> This could be due to the current user having an undefined `ExecutionPolicy`.

In PowerShell as Administrator, you could try the following:

    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Unrestricted

[ps1 cannot be loaded because running scripts is disabled on this system](https://stackoverflow.com/questions/41117421/ps1-cannot-be-loaded-because-running-scripts-is-disabled-on-this-system)
