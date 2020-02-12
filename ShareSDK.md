WeChat SDK
---

- Register and Login **[ShareSDK](http://mob.com/)**

- Create Application and Get **App Key** and **App Secret**

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/share-sdk-create-app.png]]

- Download **[ShareSDK.unitypackage](https://github.com/MobClub/New-Unity-For-ShareSDK)** and Import to Unity Project

- Register and Login **[WeChat Open Platform](https://open.weixin.qq.com/)**

- CreateMobile Application and Get **AppID** and **AppSecret**

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/wechat-open-platform-ios-app.png]]

  For **Universal Link** can write a temporary (it can be modified after passing the review) or copy from MobLink page, as shown below:

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/share-sdk-mob-link.png]]

  After passing the review you can get the **AppID** and **AppSecret**, as shown below:

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/wechat-open-platform-app-id.png]]

- Add ShareSDK component to GameObject and configure

  Remember to **Disable** you not to use the platform！

  **Note** that all with **WeChat** words need to write in the correct **App_id** and **App_secret**, not just the part shown in the screenshot!

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/share-sdk-settings.png]]

- Build with Unity and open in XCode

  If you don't have a **Apple Developer Program** you can try to delete **Associated Domains** and **Sign In with Apple**

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/xcode-share-sdk.png]]

  If you have a Bitcode error when build with XCode, you can try to set Enable Bitcode = No

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/xcode-share-sdk-bitcode.png]]
