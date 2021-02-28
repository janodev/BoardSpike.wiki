A generic API Client explained in [iOS Networking](https://github.com/janodev/BoardSpike/Wiki/iOS%20Networking).

![ApiClient](https://github.com/janodev/BoardSpike/raw/master/Wiki/apiclient.png)

Alternatives for a different design
```swift
let query = Query.tasks(in: Tasklist(3))

let client = ApiClient(baseURL, query).read()
let client = ApiClient(baseURL).read(query)
let response = ApiRequest(query).read()
```

Check using the client with property wrappers
- https://github.com/gualtierofrigerio/CombineTest
- https://dev.to/gualtierofr/examples-of-property-wrappers-15pb
