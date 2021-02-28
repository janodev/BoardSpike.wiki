This is the default template for SwiftUI projects.

![Template Xcode](https://github.com/janodev/BoardSpike/raw/master/Wiki/AppDelegate-template.png)

The UI of an iOS 13 application is known as _Scene_. Its lifecycle is managed by a SceneDelegate. 

Before iOS 13, the AppDelegate was responsible of managing the lifecycle of the UI. However, iOS 13 let us have a single application with more than one UI, so it made sense to have a dedicated object per UI.

### iOS 13 lifecycle

When an app is launched the system calls:

1. [AppDelegate.didFinishLaunchingWithOptions](https://developer.apple.com/documentation/uikit/uiapplicationdelegate/1622921-application)
2. [SceneDelegate.willConnectTo](https://developer.apple.com/documentation/uikit/uiscenedelegate/3197914-scene)
3. [SceneDelegate.sceneWillEnterForeground](https://developer.apple.com/documentation/uikit/uiscenedelegate/3197918-scenewillenterforeground)
4. [SceneDelegate.sceneDidBecomeActive](https://developer.apple.com/documentation/uikit/uiscenedelegate/3197915-scenedidbecomeactive)

When an app goes to the background the system calls:

1. [SceneDelegate.sceneWillResignActive](https://developer.apple.com/documentation/uikit/uiscenedelegate/3197919-scenewillresignactive)

These are the methods of the template project. More methods are called if implemented.

### References

* [258 Architecting Your App for Multiple Windows](https://developer.apple.com/videos/play/wwdc2019/258/)
* [259 Targeting Content with Multiple Windows](https://developer.apple.com/videos/play/wwdc2019/259/)
