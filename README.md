# HowlVault TX1000 Backup

A small Windows app that saves a copy of the firmware on your FOXPRO TX1000 remote. It only reads the remote. It cannot change or erase anything on it.

**Download:** [HowlVault-TX1000-Backup-Windows.zip](https://github.com/Dgoodwin3/howlvault-tx1000-backup-releases/releases/latest/download/HowlVault-TX1000-Backup-Windows.zip)

## How to use it

1. Unzip the download and double-click `HowlVault TX1000 Backup.exe`.
   Windows may show a blue "Windows protected your PC" box because the app is not signed. Click **More info**, then **Run anyway**.
2. Put fresh batteries in the remote and turn it off. Hold the bottom-left user button while turning it on, so the screen says FIRMWARE UPGRADE. Plug it in with a mini-USB cable. The top right of the window turns green and says "Remote connected".
3. Click **Start backup**. It takes about 5 minutes. Leave the remote plugged in.
4. When it says "Backup complete", click **Open backup location** and send the `.zip` file it made.

If it stops, put in fresh batteries and click **Try again**. It continues where it stopped.

If the window does not open at all, install the free "Microsoft Edge WebView2 Runtime" from Microsoft.

Not made, approved or endorsed by FOXPRO. This app contains no FOXPRO firmware.
