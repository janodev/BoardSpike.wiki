Super short overview: 
- A package is a file Package.swift inside a folder. It has sections indicating the iOS version etc. 
- There is a convention on where to put stuff (Sources, Tests, etc). You can change it.

In this page

- [Overview](#overview)
- [Package Layout](#package-layout)
- [Package.swift](#packageswift)
- [Xcode](#xcode)
- [Command Line](#command-line)
- [Conditionally compile](#conditionally-compile)
- [References](#references)

## Overview

### Why SPM?

- The package definition is able to produce frameworks, static libraries, or standalone projects. There is no reason to create a framework target when a package can do the same.
- It is included in Xcode and supported by Apple. 
- It is simple to use and understand. The definition of a package is self describing.
- It is better than Cocoapods because you don’t need to install Ruby, depend on a third party, or generate a workspace.

### Elements of a package

A **Swift package** is a set of files and a manifest.

- A **manifest** is a file named Package.swift, which has one or more targets.
  - A **target** specifies a product and may declare one or more dependencies.
    - A **product** is either a library or an executable.
      - A **library** contains a module that can be imported by other Swift code. A module is a set of source files that are compiled as an unit. By default, a library module exposes all of the public types and methods declared in source code, while keeping the access to internal and private code restricted to the module.
      - An **executable** is a program that can be run by the operating system.
- A **dependency** is a module required to build the code in the package. A dependency list the URL of a git repository and a version which follows Semantic versioning conventions.

A **package manager** reduces coordination cost by automatically downloading and building dependencies for a project.

The **Swift Package Manager (SPM)** is a package manager for Swift packages. Xcode 11 integrates SwiftPM to provide support for iOS, watchOS, and tvOS platforms.

## Package Layout

```
PackageName   
  ├── README.md
  ├── Package.swift         
  ├── Sources
  │   ├── MyTarget1
  │   └── MyTarget2
  └── Tests
```

| | |
|-|-|
| Package.swift	| Also called package manifest. |
| README.md | An optional file describing the package |
| Sources | Subdirectories for each of the targets. These can contain Swift, Objective-C/C++, or C/C++. Swift sources can’t be mixed with a C-family sources in the same target. |
| Tests | Subdirectories for each of the test targets |

The standard layout expects to find targets and tests targets as subdirectories of the Sources and Tests folders. It is acceptable to have no Sources directory, in which case the root directory is treated as a single module (place your sources there) or sub directories of the root are considered modules.

## Package.swift

What’s in a Package.swift file?

- minimum swift version
- package targets
- products
- source code, including tests
- dependencies to other Swift packages

What’s not supported in a Package.swift file?

- Assets
- Resources
- Binaries

Here is an example

```swift
// swift-tools-version:5.1
// The line above is mandatory. It declares the minimum Swift version needed.
import PackageDescription

let package = Package(
    name: "MyLibrary",
    platforms: [
        .macOS(.v10_15), .iOS(.v13), .tvOS(.v13),
    ],
    
    products: [
        // executables and libraries produced by the package
        .library(name: "MyLibrary", targets: ["MyLibrary"]),
    ],
    
    dependencies: [
        // dependencies in other packages
        .package(url: "https://url/of/another/package/named/Utility", from: "1.0.0"),
    ],
    
    targets: [
        // Xcode targets. A target may depend on other targets, 
        // and on products from the package dependencies stated before.
        .target(name: "MyLibrary", dependencies: ["Utility"]),
        .testTarget(name: "MyLibraryTests", dependencies: ["MyLibrary"]),
    ],
)
```

To specify dependencies:
```swift
    dependencies: [
        // you may use from: "2.0.0", .upToNextMajor(from:), .upToNextMinor(from:), .exact()
        // these you may use but not publish: branch("master"), .revision("85cfe06") 
        .package(url: "https://url/of/another/package", .upToNextMajor(from: "1.0.0"))
    ],
```

To specify a different path
```swift
    targets: [
        name: "LegacyMenu",
        path: "LegacyMenuCode" // subdirectory of root
    ],
```

To generate a dynamic library:
```swift
    .library(
        name: "LegacyMenu",
        type: .dynamic,
        targets: ["LegacyMenu"]
    )
```

To pass C defines:
```swift
    cSettings: [
        .define("SHOW_SECRET_MENU", to: "1")
    ]
```

To specify dependencies only needed for testing purposes:
```swift
import PackageDescription
let package = Package(
    name: "Hello",
    testDependencies: [
        .Package(url: "ssh://git@example.com/Tester.git", versions: Version(1,0,0)..<Version(2,0,0)),
    ]
)
```

The version number is a tag you have to push:
```bash
git tag -a 1.0.0 -m "Version 1.0.0"
git push --tags
```

## Xcode

**To open the Xcode SPM menu** go to File > Swift Packages.

![Add Package](https://github.com/j4n0/Bikini/raw/master/Wiki/SwiftPackages.png)

**Create a local package**
1. Go to File > New > Swift Package
2. On the next dialog set a name, and the project and group you want to add it to.
“Group” is the name for a folder in the Xcode tree. Unlike in other editors, there isn’t a 1:1 correspondence between groups and folders.
3. Go to the main application > Frameworks, Libraries, and Embedded Content. Click +. Add the library for the package you just created.

### Add a local package
If the package is elsewhere on the disk

When the package is elsewhere on the disk

- If the package is open in an Xcode, close it.
- Drag the folder containing Package.swift to the project.
- Note that a local package overrides a remote package with the same name. This can be used to override code you don’t own.

If the package was created from the project

- Go to the target and click + in the section “Frameworks, Libraries and Embedded Content”.
- Add the product provided by the package

On the source code

- import the name of the package

Local and remote packages are editable, but not their dependencies, because they are managed by Xcode.

**To add a local package** use the path parameter and add the dependency.
```swift
dependencies: [
    .package(path: "../Domain")  
],
targets: [
    .target(
        name: "Networking",
        dependencies: ["Domain"])
]
```

### Add a remote package

To add a package

- Click File > Swift Packages > Add Package Dependency
- Or go to Project > Swift Packages and click +.
- Or go to "Frameworks, Libraries, and Embedded Content" and click +

The steps are

- Choose Package Repository
  - Choose Package Options: Versions, Branch, Commit. The version follows semantic versioning.
    - Choose package products and targets: Product, Kind, Add to Target

What happens when you add a package?

- A new file appears: .xcodeproj > project.workspace > xcshareddata > swiftpm. It contains a Package.resolved file pointing to the specific Git commits of each dependency.
- Xcode creates a scheme per product. If there are several products there will be an additional <packageName>-Package scheme that builds all of them.
- If the package is remote there will be a section Swift Package Dependencies in the Project Navigator (⌘1).

### Review a package

To see an added package

- go to Project > Swift Packages tab.
- or click ⌘1 and look at the Swift Package Dependencies section.

### Publish a package

You created a package inside your Xcode project, and now you want to publish it as an independent package.

First copy the package to the disk.

- Hold option and drag the package node from the Project Navigator outside the project, for instance to the Desktop. This will create a copy of the package.
- Close the project.

Publish the package to GitHub

1. Go inside the created package folder, and double click the Package.swift file. This will open the package in a new Xcode instance.
2. Create a local repository: Source Control > Create Git Repositories…
3. Go to the Source Control Navigator (⌘2), right click the local repository and choose Create Remote…
4. Still from ⌘2, choose Create Tag…
5. From Xcode > Source Control push your changes, including tags.
6. From ⌘2 choose View on GitHub… and copy the clone URL

Add the remote package to your project

1. Open your original project
2. From File > Swift Packages > Add Package Dependency… add the clone URL for the GitHub repository of the package you want to add
3. Once the package is resolved we have to choose one of the products provided by the package
4. Click Finish. A new Swift Package Dependencies section will appear in the Project Navigator ⌘1.
5. Local packages have priority over remote ones, so you may want to remove the local duplicate.

Local and remote packages are editable, but not their dependencies, because they are managed by Xcode.

## Command Line

```swift
swift build
swift run
swift test
swift package

# generate Xcode project
swift package generate-xcodeproj

# generate skeleton project 
swift package init --type=library        # library
swift package init --type executable     # executable
swift package init --type system-module  # C library

# fetch dependencies
swift package fetch 

# describe the package
swift package describe

# show dependencies
swift package show-dependencies

# update dependencies
swift package update 

# build for release
swift build -c release -Xswiftc -static-stdlib
```

## Conditionally compile

To support several platforms use this code:
```swift
#if os(Linux)
  // Code specific to Linux
#elseif os(macOS)
  // Code specific to macOS
#endif

#if canImport(UIKit)
  // Code specific to platforms where UIKit is available
#endif
```

The default deployment target for each platform is

| | |
|-|-|
| macOS | 10.10 |
| iOS | 8.0 |
| tvOS | 9.0 |
| watchOS | 2.0 |
| Linux	| |

## References

- [Mint](https://github.com/yonaskolb/Mint) is able to download and run a SPM package.
- [SwiftPM package search](https://swiftpm.co/)

SPM on GitHub

- [SPM](https://github.com/apple/swift-package-manager)
- [SPM Usage](https://github.com/apple/swift-package-manager/blob/master/Documentation/Usage.md)
- [PackageDescription.md](https://github.com/apple/swift-package-manager/blob/master/Documentation/PackageDescription.md)

WWDC 
- [#410 Creating Swift Packages](https://developer.apple.com/videos/play/wwdc2019/410/)
- [#408 Adopting Swift Packages in Xcode](https://developer.apple.com/videos/play/wwdc2019/408/)
