# OFFICIAL COMPUTER BUSINESS AND ASSOCIATES

A free Hello World demo for Xbox One and Xbox Series X|S in Developer Mode. An original chiptune plays over a neon grid while a sine-wave scroller greets Magnusson, Monkeypants, and Kracker Master.

[Download the Xbox installer ZIP](https://github.com/jmhublar/xbox-hello-world-downloads/releases/latest)

## Activate Developer Mode once

1. On your Xbox, open the Microsoft Store, install **Xbox Dev Mode** by Microsoft, launch it, and leave the activation code on screen.
2. On your Mac, sign in with your Microsoft developer account. If you need one, start at [Microsoft Store developer registration](https://storedeveloper.microsoft.com/) and complete Individual developer registration.
3. Open [Manage Xbox devices](https://partner.microsoft.com/xboxconfig/devices), add a console, enter the code from your TV, and select **Agree and activate**.
4. When activation completes, choose **Switch and restart** on the Xbox. After the restart, open **Dev Home** and sign in to an Xbox profile.

## Install from your Mac

1. Download the installer ZIP from Releases and double-click it in Finder to extract it.
2. Connect the Mac and Xbox to the same local network. On your Xbox, go to **Dev Home → Home → Remote Access Settings**, enable **Xbox Device Portal**, set a portal username and password, and save.
3. In a Mac browser, open the exact HTTPS address and port shown under **Remote Access** on the TV. If the browser warns about the console's certificate, check the address against the TV before proceeding. Sign in with the portal credentials you just set.
4. In **Home → My games & apps → Add**, select **HelloWorld_1.0.2.0_x64.msix** from the extracted folder and continue.
5. At the dependency prompt, select all three files from **Dependencies/x64** together:
   - Microsoft.NET.Native.Framework.2.2.appx
   - Microsoft.NET.Native.Runtime.2.2.appx
   - Microsoft.VCLibs.x64.14.00.appx
6. Select **Start** to install. Launch **OFFICIAL COMPUTER BUSINESS AND ASSOCIATES** from Dev Home, or select it in Device Portal and use **Actions → Launch**.

To play your retail games again, choose **Dev Home → Quick actions → Leave Dev Mode**. If the console offers to delete sideloaded apps, leave that option unchecked to keep the demo for next time.

[Microsoft’s Xbox activation guide](https://learn.microsoft.com/en-us/previous-versions/windows/uwp/xbox-apps/devkit-activation) · [Device Portal setup](https://learn.microsoft.com/en-us/previous-versions/windows/uwp/xbox-apps/device-portal-xbox)
