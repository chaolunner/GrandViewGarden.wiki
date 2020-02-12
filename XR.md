Windows Mixed Reality
---

- [*WMR* quick start guide](https://docs.unity3d.com/Manual/wmr_quick_start.html)

- [Unity development overview](https://docs.microsoft.com/en-us/windows/mixed-reality/unity-development-overview)

- [MixedRealityToolkit](https://github.com/Microsoft/MixedRealityToolkit-Unity)

- [Package a UWP app with Visual Studio](https://docs.microsoft.com/en-us/windows/uwp/packaging/packaging-uwp-apps#configure-an-app-package)

  **Selected Visual Studio is missing required components and may not be able to build the generated project.**

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/missing-c++-universal-windows-platform-tools.png]]

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/install-c++-universal-windows-platform-tools.png]]

  **UWP Build Failed**

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/communication-blocking-file-conflict.png]]

  Delete Windows.ApplicationModel.CommunicationBlocking.CommunicationBlockingContract.winmd file

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/delete-communication-blocking-file.png]]

- [Using SteamVR with Windows Mixed Reality](https://docs.microsoft.com/en-us/windows/mixed-reality/enthusiast-guide/using-steamvr-with-windows-mixed-reality)

Magic Leap
---

- [Setting up your device for development](https://creator.magicleap.com/learn/guides/setting-up-your-device-for-development) - Connect to computer need to turn on dev mode (maybe need to VPN, because of GFW)

- [Install the Tools](https://creator.magicleap.com/learn/guides/develop-setup)

- [Get a Developer Certificate](https://creator.magicleap.com/learn/guides/developer-certificates)

- [Build and Run a Unity App on the Device](https://creator.magicleap.com/learn/guides/sdk-deploy-unity-app-to-device)

Environment Reflections don't work on iOS AR
---

For now, not sure why set the **Environmental Reflection Source** to **Skybox** but the Skybox material don't work in build. 

One solution is to set the **Environmental Reflection Source** to **Custom**, and set a Cubemap.

Maybe its a Unity version bug, I test at Unity2019.2.10f1 and Unity2019.2.11f1, both don't work.

[Using a Vive Tracker without HMD](https://github.com/sergiobd/ViveTrackerUtilities)
---
