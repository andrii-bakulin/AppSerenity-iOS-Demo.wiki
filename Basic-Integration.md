# Import AppSerenitySDK & Configure Xcode project

1. Copy folder `AppSerenitySDK` into your Xcode project and add it to all targets

2. Open **Target > Build Settings > Architectures** and confirm that your Xcode project uses Base SDK version 9.0 or greater and that it does not use the `armv6` architecture

3. Add the following libraries and frameworks to **Target > Build Phases > Link Binary With Libraries**:
- `libz.1.2.5.tbd`
- `Accelerate.framework` (for FbAds)
- `AdSupport.framework`
- `AudioToolbox.framework`
- `AVFoundation.framework`
- `CoreGraphics.framework`
- `CoreMedia.framework`
- `CoreTelephony.framework`
- `JavaScriptCore.framework`
- `MessageUI.framework`
- `MobileCoreServices.framework`
- `SafariServices.framework` (Set to Optional) - since 7.1.0
- `Social.framework` (Set to Optional)
- `StoreKit.framework` (Set to Optional)
- `SystemConfiguration.framework`
- `WatchConnectivity.framework` (Set to Optional)
- `WebKit.framework` (Set to Optional)

4. Add next linker flags to **Target > Build Settings > Linking > Other Linker Flags**:
- `-ObjC`
- `-fobjc-arc`

5. Disable Bitcode. Open **Target > Build Settings > Enable Bitcode** and set it to `NO`

6. Configuring App Transport Security (Disable ATS)

---

# Configure SKAdNetworkItems keys

Add the next lines to the `project.plist` file:

```
<key>SKAdNetworkItems</key>
<array>
    <!-- AdColony -->
    <dict><key>SKAdNetworkIdentifier</key><string>4PFYVQ9L8R.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>YCLNXRL5PM.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>V72QYCH5UU.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>TL55SBB4FM.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>T38B2KH725.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>PRCB7NJMU6.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>PPXM28T8AP.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>MLMMFZH3R3.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>KLF5C3L5U5.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>HS6BDUKANM.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>C6K4G5QG8M.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>9T245VHMPL.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>9RD848Q2BZ.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>8S468MFL3Y.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>7UG5ZH24HU.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>4FZDC2EVR5.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>4468KM3ULZ.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>3RD42EKR43.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>2U9PT9HC89.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>M8DBW4SV7C.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>7RZ58N8NTL.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>EJVT5QM6AK.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>5LM9LJ6JB7.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>44JX6755AQ.skadnetwork</string></dict>
    <dict><key>SKAdNetworkIdentifier</key><string>MTKV5XTK9E.skadnetwork</string></dict>

    <!-- Admob -->
    <dict><key>SKAdNetworkIdentifier</key><string>cstr6suwn9.skadnetwork</string></dict>

    <!-- AppLovin -->
    <!-- ? -->

    <!-- Chartboost -->
    <dict><key>SKAdNetworkIdentifier</key><string>F38H382JLK.skadnetwork</string></dict>

    <!-- UnityAds -->
    <dict><key>SKAdNetworkIdentifier</key><string>4DZT52R2T5.skadnetwork</string></dict>
</array>

...

<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
    
    <!-- Chartboost -->
    <key>NSAllowsArbitraryLoadsForMedia</key>
    <true/>
    <key>NSAllowsArbitraryLoadsInWebContent</key>
    <true/>
</dict>
```

---

# Additional Setup for Admob

Add the next lines to the `plist` file

```
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-000000000000000~0000000000</string>
```

---

# Additional Setup for AdColony

Source: https://github.com/AdColony/AdColony-iOS-SDK-3/wiki/Project-Setup

### Configuring URL Schemes

With the release of iOS 9, Apple also restricted usage of the canOpenURL: API, which AdColony uses to make decisions about whether or not we can land users in certain apps from our Dynamic End Cards (DECs). For example, one of our ad units could be for a new movie, and the associated DEC may present functionality to the user that allows them to send a tweet about it using the Twitter app. This kind of functionality is still possible in iOS 9, but publishers must enable it for the applications AdColony links to by authorizing each app’s URL scheme in their plist. Note that if the schemes are not added, users will be taken to the app’s website instead, which may result in an undesirable user experience - having to login to the site, for example. In order to enable deep-linking for the apps the AdColony SDK uses, please add the following entry to your app's plist:

```
<key>LSApplicationQueriesSchemes</key>
<array>
<string>fb</string>
<string>instagram</string>
<string>tumblr</string>
<string>twitter</string>
</array>
```

### Configuring Privacy Controls (Optional)

In iOS 10, Apple has extended the scope of its privacy controls by restricting access to features like the camera, photo library, etc. In order to unlock rich, immersive experiences in the SDK that take advantage of these services, please add the following entry to your apps plist:

```
<key>NSPhotoLibraryUsageDescription</key>
<string>Some ad content may require access to the photo library.</string>
<key>NSCameraUsageDescription</key>
<string>Some ad content may access camera to take picture.</string>
<key>NSMotionUsageDescription</key>
<string>Some ad content may require access to accelerometer for interactive ad experience.</string>
```

# Initialize AppSerenitySDK:

In `AppDelegate.m` add:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    ...
    [AppSerenity startSessionWithAppId:@"APPSERENITY_APP_ID" appSecret:@"APPSERENITY_SECRET"];
    return YES;
}
```

### Next Steps
- [Banners](banners)
- [Interstitial Ads](interstitial)
- [Rewarded Video Ads](rewarded-video)
- [Additional Methods](additional-methods)
