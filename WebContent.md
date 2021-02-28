To load HTML content in iOS you may use
* UIWebView. Now deprecated.
* WKWebView. This can’t be used to sign in with Google.
* SFSafariViewController

When you try to run the Google sign on in a WKWebView you get the following message:
<blockquote>Google can’t sign you in safely inside this app. You can use Google sign-in by visiting this app’s website in a browser like Safari or Chrome.</blockquote>

WKWebView provides several improvements: 60 FPS using hardware acceleration and Core Animation, faster JavaScript, built-in gestures, and others. 

SFSafariViewController is a Safari embedded in your application. 
* It has a read only URL field and a Done button to go back to your application.
* Same sharing options as those offered by Safari
* Password, Credit Card and Contact Card AutoFill
* Cookies shared with Safari
* Safari Reader
* Content Blocking provided by the app
* It does NOT allow you to intercept URLs.

See also
- [SFSafariViewController](https://developer.apple.com/documentation/safariservices/sfsafariviewcontroller)
- [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview)
