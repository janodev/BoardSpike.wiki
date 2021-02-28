The localization files in package BikiniUI are in the bundle of the main app. They are loaded with code similar to this:
```swift
let key = "Add Task"
let bundle = Bundle(identifier: "main.app.identifier")
NSLocalizedString(key, tableName: "Localization", bundle: bundle, value: key, comment: "")
```

To understand the implementation look for these two files in the project: [`i18n.swift`](https://github.com/janodev/BoardSpike/blob/master/UI/BikiniUI/Sources/BikiniUI/i18n.swift), [`Localization.strings`](https://github.com/janodev/BoardSpike/blob/master/App/BikiniApp/en.lproj/Localization.strings).

![i18n implementation](https://github.com/janodev/BoardSpike/raw/master/Wiki/i18n.png)

The reason for localization being elsewhere is that the UI is in a Swift Package, which doesn’t support localization files, or any resources at all. There are two workarounds for this:

- Encode resources as Base64 inside source code. This increases resource size by 33%.
- Move resource files to the main bundle and reference them from your package. This requires knowing in advance the identifier of the main bundle.

The second is the simplest to implement, and works here because the this package is not intended to be used elsewhere. 