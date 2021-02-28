### Install dependency

```swift
.package(url: "https://github.com/apple/swift-log.git", from: "1.0.0"),
...
.target(name: "ExampleApp", dependencies: ["Logging"]),
```

### Log

```swift
import Logging
let logger = Logger(label: "com.example.arbitrary.label")
logger.info("hello")
```

If you add metadata to a logger, it appears on all messages:
```swift
var logger = logger
logger[metadataKey: "request-uuid"] = "\(UUID())"
logger.info("hello world")

// 2019-03-13T18:30:02+0000 info: request-uuid=F8633013-3DD8-481C-9256-B296E43443ED hello world
```

Log only string literals or interpolated string literals, but not variables:
```swift
logger.info("hello world")
logger.info("\(stringIAlreadyHave)")

let message = "hello world"
logger.info(message) // this is not compatible with Swift v1
```

### Create a logging backend

- Write a struct that implements LogHandler.
- Run this before logging:
```swift
LoggingSystem.bootstrap(YourHandler.init)
```
Calling LoggingSystem.bootstrap more than once leads to undefined behavior, likely a crash.

This is the LogHandler protocol:
```swift
public protocol LogHandler {
    func log(level: Logger.Level, message: Logger.Message, metadata: Logger.Metadata?, file: String, function: String, line: UInt)
    subscript(metadataKey _: String) -> Logger.Metadata.Value? { get set }
    var metadata: Logger.Metadata { get set }
    var logLevel: Logger.Level { get set }
}
```
It controls three things:

- logging messages
- log level
- metadata. This you can set as a whole or by subscript key.

A message is originally sent to the Logger class, which will pass it to the handler’s log method depending on the handler’s log level.

### UML

![SwiftLog](https://github.com/janodev/BoardSpike/raw/master/Wiki/apple-swift-log.png)

### References

- https://github.com/apple/swift-log
