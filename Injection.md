The dependencies are injected with an object exposed on a global variable.

There is a Container.swift file in each package that looks like this:
```swift
public typealias Dependencies = HasCredentialsStore & HasLogger

public class Container: Dependencies
{
    public let credentialsStore: CredentialsStore = KeychainCredentialsStore()
    
    public let logger: Logger = {
        let handlerFactory = OSLogLogger.factory(osLogCategory: "launchpad")
        LoggingSystem.bootstrap(handlerFactory)
        var logger = Logger(label: "com.bikini.board")
        logger.logLevel = .debug
        return logger
    }()
}

public var container: Dependencies = Container()
var log: Logger { return container.logger }
```

The container.swift in the main application re-sets the container variable of each package:
```swift
public var container: Dependencies = {
    let container = Container()
    BikiniLaunchpad.container = container
    BikiniNetwork.container = container
    BikiniUI.container = container
    return container
}()
```