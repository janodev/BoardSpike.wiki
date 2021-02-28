## URLSession

This is the Apple code used to do networking in iOS. The central class is URLSession.

![NSURLsession.png](https://github.com/janodev/networking/raw/master/wiki/URLsession-a.png)

To make a network connection:

1. **Create a session**. It can be a default session, or custom, or custom plus a delegate.
2. **Configure the session** if you create a custom session. You can do this passing a URLSessionConfiguration object. Once you create a custom session you probably want to reuse it for all network requests in your application, so you should retain it somewhere.
3. **Perform the request**. Here you either ask for data, or download a file, or upload a file. If you set a delegate before, you will receive callbacks while the request is running. These callbacks let you track the progress, or respond to authentication challenges.
4. **Manage the session**. This is rare.

Example code
```swift
import Foundation

// session configuration
let config = URLSessionConfiguration.default
config.httpAdditionalHeaders = [
    "Accept": "application/json"
]

// create session
let session = URLSession(configuration: config)

// prepare request
let request = URLRequest(url: URL(string: "https://google.com")!)

// handle response
let dataTask = session.dataTask(with: request, completionHandler: { (data, response, error) -> Void in
    if let data = data, let string = String(data: data, encoding: .isoLatin1) {
        print(string)
    }
})

// launch request
dataTask.resume()
```
Here are the different ways you can create a session:

![URL Session creation](https://github.com/janodev/networking/raw/master/wiki/urlsession-creation.png)

This is a simplified version of the URLSession class hierarchy we saw earlier:

![URL Session](https://github.com/janodev/networking/raw/master/wiki/URLSession-b.png)

And the rest of classes related to the URL loading system:

![URL Related](https://github.com/janodev/networking/raw/master/wiki/URL-related-a.png)

See the documentation of the [URL Loading System](https://developer.apple.com/documentation/foundation/url_loading_system) for details.