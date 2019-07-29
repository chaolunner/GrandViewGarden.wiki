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

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/jenkins-command-line-build-ios.png]]

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/xcode-export-config.png]]
