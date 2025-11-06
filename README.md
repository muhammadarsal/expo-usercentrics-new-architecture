# Usercentrics React Native New Architecture Build Error Demo

## Getting Started

Follow these steps to run the project:

1. Install dependencies:
   ```bash
   npm install
   ```

2. Prebuild the project:
   ```bash
   npx expo prebuild --clean
   ```

3. Run on iOS (❌ This step fails)
```bash
npx expo run:ios
```

***Error:***
```bash
› Executing expousercentricsnewarchitecture » [CP] Check Pods Manifest.lock
› Executing expousercentricsnewarchitecture » [Expo] Configure project
› Copying   ios/expousercentricsnewarchitecture/Supporting/Expo.plist ➜ ./Expo.plist
› Compiling expousercentricsnewarchitecture » SplashScreen.storyboard
› Linking   expousercentricsnewarchitecture » __preview.dylib
› Copying   ./PrivacyInfo.xcprivacy ➜ ios/expousercentricsnewarchitecture/PrivacyInfo.xcprivacy

❌  (ios/Pods/Headers/Public/React-Fabric/react/renderer/core/EventBeat.h:10:10)

   8 | #pragma once
   9 | 
> 10 | #include <atomic>
     |          ^ 'atomic' file not found
  11 | #include <functional>
  12 | #include <memory>
  13 | 


❌  (ios/Pods/Headers/Public/React-Fabric/react/renderer/components/view/BaseViewEventEmitter.h:10:10)

   8 | #pragma once
   9 | 
> 10 | #include <memory>
     |          ^ 'memory' file not found
  11 | #include <mutex>
  12 | 
  13 | #include <react/renderer/core/LayoutMetrics.h>


❌  (ios/Pods/Headers/Public/ExpoHead/LinkPreviewNativeNavigation.h:3:9)

  1 | // Copyright 2015-present 650 Industries. All rights reserved.
  2 | 
> 3 | #import <RNScreens/RNSDismissibleModalProtocol.h>
    |         ^ could not build module 'RNScreens'
  4 | #import <RNScreens/RNSTabBarController.h>
  5 | 
  6 | @interface LinkPreviewNativeNavigationObjC : NSObject

› Preparing expousercentricsnewarchitecture » Info.plist
    Run script build phase '[CP-User] [Hermes] Replace Hermes for the right configuration, if needed' will be run during every build because it does not specify any outputs. To address this issue, either add output dependencies to the script phase, or configure it to run in every build by unchecking "Based on dependency analysis" in the script phase. (in target 'hermes-engine' from project 'Pods')

› 3 error(s), and 1 warning(s)

CommandError: Failed to build iOS project. "xcodebuild" exited with error code 65.

```
