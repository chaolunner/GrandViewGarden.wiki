Setup Jenkins
---

- Add Unity3d Plugin

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/PluginManager.png]]

- Manage Jenkins -> Global Tool Configuration

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/GlobalToolConfiguration.png]]

- Add Android Sdk

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/EnvironmentVariables.png]]

- If you have submodules, you need to check the two toggles in the red box

- You need to select github credentials(No github options? Look down)

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/SourceCodeManagement.png]]

- Create github Credentials

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/JenkinsCredentialsProvider.png]]

- Build commands

  - [Unity3dBuilder Plugin](https://wiki.jenkins.io/display/JENKINS/Unity3dBuilder+Plugin)

  - [Command line arguments](https://docs.unity3d.com/Manual/CommandLineArguments.html)

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/Build.png]]

How to do a iOS Build
---

- [Register a New Identifier](https://developer.apple.com/account)

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/apple-app-identifier.png]]

- [Register a New Provisioning Profile](https://developer.apple.com/account)

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/apple-app-store-profile.png]]

- `ld: could not reparse object file in bitcode bundle: 'Invalid bitcode version (Producer: '1001.0.46.4.0_0' Reader: '1000.11.45.5_0')', using libLTO version 'LLVM version 10.0.0, (clang-1000.11.45.5)' for architecture arm64`

  This could also happen if you have two different Xcode versions installed side by side and then building with one that points to wrong command line tools.

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/xcode-command-line-tools.png]]

  Select the xcode version at runtime.

  - Use EnvInject plugin

  - for jobs that require the non default do something like

    `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`

    [[https://github.com/chaolunner/FateForSpeed/wiki/images/xcode-developer-dir.png]]

- Build and Export

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/xcode-ios-build.png]]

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

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/jenkins-command-line-build-ios.png]]

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/xcode-export-config.png]]

- TestFlight

  - [New App at App Store Connect](https://appstoreconnect.apple.com)

    [[https://github.com/chaolunner/FateForSpeed/wiki/images/app-store-connect-new-app.png]]

  - Jenkins Export Settings

    [[https://github.com/chaolunner/FateForSpeed/wiki/images/xcode-upload-config.png]]

  - Jenkins Upload Commands

    ```
	#Xcode10 or before
	#ALTOOLPATH=/Applications/Xcode.app/Contents/Applications/Application\ Loader.app/Contents/Frameworks/ITunesSoftwareService.framework/Versions/A/Support/altool
	#"${ALTOOLPATH}" --upload-app --file "${WORKSPACE}/Builds/${BUILD_NUMBER}/Unity-iPhone.ipa" --username user@apple.id --password @keychain:"Application Loader: user@apple.id"

	#Xcode11 or later
	xcrun altool --upload-app --file "${WORKSPACE}/Builds/${BUILD_NUMBER}/Unity-iPhone.ipa" --username user@apple.id --password @keychain:"Application Loader: user@apple.id"
	```

	[[https://github.com/chaolunner/FateForSpeed/wiki/images/xcode-upload-command.png]]

	"Error Domain=NSCocoaErrorDomain Code=-1011 \"Authentication failed\" UserInfo={NSLocalizedDescription=Authentication failed, NSLocalizedFailureReason=Unable to get authorization for username 'user@apple.id' and password provided.}"

	**The above mistake maybe is you enabled TWO-FACTOR Authentication, what you need to do is Generate APP-SPECIFIC PASSWORDS.**

	[[https://github.com/chaolunner/FateForSpeed/wiki/images/generate-app-specific-password.png]]

Xcode build with exportOptionsPlist
---

- exportOptionsAdHoc.plist

  ```
  <?xml version="1.0" encoding="UTF-8"?>
  <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
  <plist version="1.0">
  <dict>
    <key>method</key>
    <string>ad-hoc</string>
  </dict>
  </plist>
  ```

- exportOptionsRelease.plist

  ```
  <?xml version="1.0" encoding="UTF-8"?>
  <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
  <plist version="1.0">
  <dict>
    <key>method</key>
    <string>app-store</string>
  </dict>
  </plist>
  ```

- xcodebuild -exportArchive

  ```
  AdHoc
  xcodebuild -exportArchive -archivePath ~/Desktop/build/AdHoc/AdHoc.xcarchive -exportPath ~/Desktop/build/AdHoc -exportOptionsPlist ~/Desktop/build/AdHoc/exportOptionsAdHoc.plist

  Release
  xcodebuild -exportArchive -archivePath ~/Desktop/build/Release/Release.xcarchive -exportPath ~/Desktop/build/Release -exportOptionsPlist ~/Desktop/build/Release/exportOptionsRelease.plist

  Folders and Files on my desktop:
  build
    AdHoc
      AdHoc.xcarchive
      exportOptionsAdHoc.plist
    Release
    exportOptionsRelease.plist
    Release.xcarchive


  All Available keys for -exportOptionsPlist:

    compileBitcode : Bool

      For non-App Store exports, should Xcode re-compile the app from bitcode? Defaults to YES.

    embedOnDemandResourcesAssetPacksInBundle : Bool

      For non-App Store exports, if the app uses On Demand Resources and this is YES, asset packs are embedded in the app bundle so that the app can be tested without a server to host asset packs. Defaults to YES unless onDemandResourcesAssetPacksBaseURL is specified.

    iCloudContainerEnvironment

      For non-App Store exports, if the app is using CloudKit, this configures the "com.apple.developer.icloud-container-environment" entitlement. Available options: Development and Production. Defaults to Development.

    manifest : Dictionary

      For non-App Store exports, users can download your app over the web by opening your distribution manifest file in a web browser. To generate a distribution manifest, the value of this key should be a dictionary with three sub-keys: appURL, displayImageURL, fullSizeImageURL. The additional sub-key assetPackManifestURL is required when using on demand resources.

    method : String

      Describes how Xcode should export the archive. Available options: app-store, ad-hoc, package, enterprise, development, and developer-id. The list of options varies based on the type of archive. Defaults to development.

    onDemandResourcesAssetPacksBaseURL : String

      For non-App Store exports, if the app uses On Demand Resources and embedOnDemandResourcesAssetPacksInBundle isn't YES, this should be a base URL specifying where asset packs are going to be hosted. This configures the app to download asset packs from the specified URL.

    teamID : String

      The Developer Portal team to use for this export. Defaults to the team used to build the archive.

    thinning : String

      For non-App Store exports, should Xcode thin the package for one or more device variants? Available options: <none> (Xcode produces a non-thinned universal app), <thin-for-all-variants> (Xcode produces a universal app and all available thinned variants), or a model identifier for a specific device (e.g. "iPhone7,1"). Defaults to <none>.

    uploadBitcode : Bool

      For App Store exports, should the package include bitcode? Defaults to YES.

    uploadSymbols : Bool

      For App Store exports, should the package include symbols? Defaults to YES.
  ```