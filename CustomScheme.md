An iOS application may register itself to handle a custom URL scheme. Loading an URL in iOS with that custom scheme will invoke the application to handle it. For instance, if the application Potato registers `potatoapp:` and Safari tries to load a URL `potatoapp://anything`, iOS will wake up the Potato application and pass it that URL.

## How to register a scheme

To register the custom scheme `potatoapp` to an application with bundle id `com.potato.app` you must add the following to the `Info.plist` file:
```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>potatoApp</string>
        </array>
        <key>CFBundleURLName</key>
        <string>com.potato.app</string>
    </dict>
</array>
```

## How to handle the scheme

In iOS 13 calling a custom scheme will invoke the method openURLContexts of the UIWindowSceneDelegate.

```swift
func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>)
```

Before iOS 13 it would call

```swift
func open(_ url: URL, with options: [UIApplicationOpenURLOptionsKey : Any] = [:], approved isApproved: Bool = false) -> Bool
```