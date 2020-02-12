Setup Jenkins
---

- Add Unity3d Plugin

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/PluginManager.png]]

- Manage Jenkins -> Global Tool Configuration

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/GlobalToolConfiguration.png]]

- Add Android Sdk

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/EnvironmentVariables.png]]

- If you have submodules, you need to check the two toggles in the red box

- You need to select github credentials(No github options? Look down)

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/SourceCodeManagement.png]]

- Create github Credentials

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/JenkinsCredentialsProvider.png]]

- Build commands

  - [Unity3dBuilder Plugin](https://wiki.jenkins.io/display/JENKINS/Unity3dBuilder+Plugin)

  - [Command line arguments](https://docs.unity3d.com/Manual/CommandLineArguments.html)

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/Build.png]]

How to do a iOS Build
---

- [Register a New Identifier](https://developer.apple.com/account)

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/apple-app-identifier.png]]

- [Register a New Provisioning Profile](https://developer.apple.com/account)

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/apple-app-store-profile.png]]

- `ld: could not reparse object file in bitcode bundle: 'Invalid bitcode version (Producer: '1001.0.46.4.0_0' Reader: '1000.11.45.5_0')', using libLTO version 'LLVM version 10.0.0, (clang-1000.11.45.5)' for architecture arm64`

  This could also happen if you have two different Xcode versions installed side by side and then building with one that points to wrong command line tools.

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/xcode-command-line-tools.png]]

  Select the xcode version at runtime.

  - Use EnvInject plugin

  - for jobs that require the non default do something like

    `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`

    [[https://github.com/chaolunner/GrandViewGarden/wiki/images/xcode-developer-dir.png]]

- Build and Export

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/xcode-ios-build.png]]

  ```
  echo "Remove old build data"
  rm -rf ./Builds/UnityBuild
  mkdir ./Builds/UnityBuild
  mkdir ./Builds/${BUILD_NUMBER}
  echo "Environment Variables"
  env
  ```

  ```
  -quit -batchmode -nographics -executeMethod Jenkins.CommandLineBuildiOS
  ```

  ```
  cd "${WORKSPACE}/Builds/UnityBuild/"

  xcodebuild -scheme "Unity-iPhone" archive \
	-archivePath "${WORKSPACE}/Builds/UnityBuild/Unity-iPhone.xcarchive"\
	-allowProvisioningUpdates \
    #ENABLE_BITCODE="No" \
    
  xcodebuild -exportArchive \
	-archivePath "${WORKSPACE}/Builds/UnityBuild/Unity-iPhone.xcarchive" \
    -allowProvisioningUpdates \
    -exportPath "${WORKSPACE}/Builds/${BUILD_NUMBER}" \
    -exportOptionsPlist "${HOME}/.jenkins/ExportOptions/${ProjectName}.plist"
  ```

  **Enabled ENABLE_BITCODE="No" when 'Invalid bitcode version (Producer: '1001.0.46.4.0_0' Reader: '1000.11.45.5_0')' happened and you don't set the DEVELOPER_DIR or you have third part library that don't support bitcode!**

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/jenkins-command-line-build-ios.png]]

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/xcode-export-config.png]]

- TestFlight

  - [New App at App Store Connect](https://appstoreconnect.apple.com)

    [[https://github.com/chaolunner/GrandViewGarden/wiki/images/app-store-connect-new-app.png]]

  - Jenkins Export Settings

    [[https://github.com/chaolunner/GrandViewGarden/wiki/images/xcode-upload-config.png]]

  - Jenkins Upload Commands

    ```
	#Xcode10 or before
	#ALTOOLPATH=/Applications/Xcode.app/Contents/Applications/Application\ Loader.app/Contents/Frameworks/ITunesSoftwareService.framework/Versions/A/Support/altool
	#"${ALTOOLPATH}" --upload-app --file "${WORKSPACE}/Builds/${BUILD_NUMBER}/Unity-iPhone.ipa" --username user@apple.id --password @keychain:"Application Loader: user@apple.id"

	#Xcode11 or later
	xcrun altool --upload-app --file "${WORKSPACE}/Builds/${BUILD_NUMBER}/Unity-iPhone.ipa" --username user@apple.id --password @keychain:"Application Loader: user@apple.id"
	```

	[[https://github.com/chaolunner/GrandViewGarden/wiki/images/xcode-upload-command.png]]

	"Error Domain=NSCocoaErrorDomain Code=-1011 \"Authentication failed\" UserInfo={NSLocalizedDescription=Authentication failed, NSLocalizedFailureReason=Unable to get authorization for username 'user@apple.id' and password provided.}"

	**The above mistake maybe is you enabled TWO-FACTOR Authentication, what you need to do is Generate APP-SPECIFIC PASSWORDS.**

	[[https://github.com/chaolunner/GrandViewGarden/wiki/images/generate-app-specific-password.png]]

How to download an app from a web by a manifest file
---

- Create a html file

  ```
  <link rel="apple-touch-icon" sizes="128x128" href="https://.../image512x512.png">
  <a href="itms-services://?action=download-manifest&url=https://.../manifest.plist">Install APP</a>
  ```

- Reference [XCode build with exportOptionsPlist](https://github.com/chaolunner/GrandViewGarden/wiki/XCode) 

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/xcode-manifest-plist.png]]

  Add a manifest key to exportOptionsPlist.

[Publish Over FTP Plugin](https://wiki.jenkins.io/display/JENKINS/Publish+Over+FTP+Plugin)
---

[[https://github.com/chaolunner/GrandViewGarden/wiki/images/jenkins-ftp-transfers.png]]

**Transfer Set Source files** use a path relative to the workspace.

If you don't set **Remove prefix**, you will get the structure like this `/htdocs/builds/TAYCAN/Builds/${BUILD_NUMBER}/**`.