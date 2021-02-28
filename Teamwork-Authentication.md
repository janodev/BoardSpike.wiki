Contents
- [Login/Password](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#loginpassword)
  - [API Endpoint](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#api-endpoint)
  - [Authorization code](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#authorization-code)
  - [Access token](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#access-token)
  - [Testing the access token](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#testing-the-access-token)
- [Web Login](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#web-login)
  - [What is it?](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#what-is-it)
  - [Web View in iOS](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#web-view-in-ios)
  - [Callback with a custom scheme](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#callback-with-a-custom-scheme)
  - [Initial URLs](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#initial-urls)
    - [Log in with login and password](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#log-in-with-login-and-password)
    - [Log in with Google](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#log-in-with-google)
    - [Log in with SSO](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#log-in-with-sso)
- [Pretty printing JSON](https://github.com/janodev/BoardSpike/wiki/Teamwork-Authentication#pretty-printing-json)


# Login/Password
## API Endpoint

```bash
curl 'https://www.teamwork.com/launchpad/v1/accounts.json?generic=true' \
-X POST \
-H 'Accept: application/json, text/plain, */*' \
-H 'Referer: https://www.teamwork.com/launchpad/login?redirect_uri=tw-mobile%3A%2F%2Fauth&source=ios&product=projects' \
-H 'Content-Type: application/json;charset=utf-8' \
-d '{ "username":"alejandro.ramirez@teamwork.com", "email":"alejandro.ramirez@teamwork.com", "password":"australia18", "rememberMe":false }' \
| python -mjson.tool
```

```json
{
    "accounts": [
        {
            "installation": {
                "id": 588434,
                "apiEndPoint": "https://testingtheiosappwithanemptyprojectinc.eu.teamwork.com/",
                "region": "EU",
                "url": "https://testingtheiosappwithanemptyprojectinc.eu.teamwork.com/",
                "company": {
                    "id": 150787,
                    "name": "Beforeigners",
                    "logo": ""
                },
                "logo": "",
                "name": "Testing the iOS App with an empty project Inc.",
                "projectsEnabled": true,
                "deskEnabled": false,
                "chatEnabled": false
            },
            "user": {
                "id": 471466,
                "firstName": "Alejandro",
                "lastName": "Ramirez",
                "email": "alejandro.ramirez@teamwork.com",
                "avatar": "https://s3-eu-west-1.amazonaws.com/tw-eu-files/588434/userAvatar/twia_fd233d46c8c9c58722aa81a3b0885849.png",
                "company": {
                    "id": 150787,
                    "name": "Beforeigners",
                    "logo": "https://s3-eu-west-1.amazonaws.com/tw-eu-files/"
                }
            }
        }
    ],
    "status": "ok"
}
```

## Authorization code

```json
curl 'https://testingtheiosappwithanemptyprojectinc.eu.teamwork.com/launchpad/v1/login.json?appAuth=true' \
-X POST \
-H 'Accept: application/json, text/plain, */*' \
-H 'Content-Type: application/json;charset=utf-8' \
-d '{"username":"alejandro.ramirez@teamwork.com", "email":"alejandro.ramirez@teamwork.com", "password":"australia18", "rememberMe":false, "redirect_uri":"tw-mobile://auth", "state":"", "client_id":"", "scope":[]}' \
| python -mjson.tool
```

```json
{
    "app": {
        "id": 0,
        "ownerId": 0,
        "code": "",
        "clientId": "",
        "scope": [
            "projects",
            "desk",
            "chat",
            "crm",
            "spaces"
        ],
        "name": "auth",
        "logo": "",
        "url": "auth",
        "dateCreated": null,
        "dateUpdated": null,
        "isValidated": true,
        "consentRequired": false
    },
    "code": "564b6039-ed78-4aaa-a18d-0c675ba518e4",
    "gdprSeen": true,
    "installation": {
        "id": 588434,
        "apiEndPoint": "https://testingtheiosappwithanemptyprojectinc.eu.teamwork.com/",
        "region": "EU",
        "url": "https://testingtheiosappwithanemptyprojectinc.eu.teamwork.com/",
        "company": {
            "id": 150787,
            "name": "Beforeigners",
            "logo": ""
        },
        "logo": "",
        "name": "Testing the iOS App with an empty project Inc.",
        "projectsEnabled": true,
        "deskEnabled": false,
        "chatEnabled": false
    },
    "status": "ok",
    "userId": 471466,
    "usernameInfo": {
        "username": "",
        "hasChanged": false
    }
}
```

## Access token

```bash
curl 'https://www.teamwork.com/launchpad/v1/token.json' \
-X POST \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/plain, */*' \
-d '{"code":"564b6039-ed78-4aaa-a18d-0c675ba518e4"}' | python -mjson.tool
```

This call can be made to any of these URLs:

- www.teamwork.com/launchpad/v1/token.json
- testingtheiosappwithanemptyprojectinc.eu.teamwork.com/launchpad/v1/token.json

```json
{
    "access_token": "tkn.v1_OWM2NGE0ZGMtZjBhOC00MjI2LWI1YWYtNGYyZDJlYTczYmMyLTU4ODQzNC40NzE0NjYuRVU=",
    "installation": {
        "id": 588434,
        "apiEndPoint": "https://testingtheiosappwithanemptyprojectinc.eu.teamwork.com/",
        "region": "EU",
        "url": "https://testingtheiosappwithanemptyprojectinc.eu.teamwork.com/",
        "company": {
            "id": 150787,
            "name": "Beforeigners",
            "logo": ""
        },
        "logo": "",
        "name": "Testing the iOS App with an empty project Inc.",
        "projectsEnabled": true,
        "deskEnabled": false,
        "chatEnabled": false
    },
    "status": "ok",
    "user": {
        "id": 471466,
        "firstName": "Alejandro",
        "lastName": "Ramirez",
        "email": "alejandro.ramirez@teamwork.com",
        "avatar": "https://s3-eu-west-1.amazonaws.com/tw-eu-files/588434/userAvatar/twia_fd233d46c8c9c58722aa81a3b0885849.png",
        "company": {
            "id": 150787,
            "name": "Beforeigners",
            "logo": "https://s3-eu-west-1.amazonaws.com/tw-eu-files/"
        }
    }
}
```

## Testing the access token

```bash
curl 'https://testingtheiosappwithanemptyprojectinc.eu.teamwork.com/projects.json' \
-v \
-H "Accept: application/json" \
-H "Authorization: Bearer tkn.v1_MDY0YmRmZDktODFlNC00Nzk0LTlmOWMtODM2YmM3ODBlNmVhLTU4ODQzNC40NzE0NjYuRVU=" \
| jq -M
```

Because the token is tied to an installation id, shard, and user id in Redis, you can use any subdomain and still get the same results. For instance, `https://ANYTHING.eu.teamwork.com/projects.json'`

But it still needs to be in the eu region if your installation is there. This wouldn’t work (I removed the .eu part): `https://ANYTHING.teamwork.com/projects.json'`

# Web Login

## What is it?

The web login presents three ways of login

- Login and password
- Log in with Google
- SSO

The URL is https://www.teamwork.com/launchpad/login. Upon successful completion of the login, it defaults to load the web site version of Teamwork Projects in the web view.

## Web View in iOS

You can load the web login using SFSafariViewController or Safari.

Note that if you attempt to run the authentication flow in WKWebView you will get a message like this: 

> Google can’t sign you in safely inside this app. You can use Google sign-in by visiting this app’s website in a browser like Safari or Chrome. 

This can be avoided passing the custom user agent that SFSafariViewController or Safari uses. For instance, the user agent of SFSafariViewController: _User-Agent: Mozilla/5.0 (iPhone; CPU iPhone OS 13_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.4 Mobile/15E148 Safari/604.1_

## Callback with a custom scheme

If we include a redirect_uri parameter in the web login URL, it will return control to the iOS application instead loading the web view. For instance, if the custom scheme is potatoapp, the URL should be

```
https://www.teamwork.com/launchpad/login?redirect_uri=potatoapp%3A%2F%2Fauth
```

Note that the parameter value is `potatoapp%3A%2F%2Fauth`, which is the URL encoded version of potatoapp://auth. The host component (auth) is irrelevant, it can be any non empty string.

The callback will be received in the following methods

- iOS 13: openURLContexts of the SceneDelegate
- Previous versions: open method of the UIAppDelegate’s

The callback will be a URL containing the authorization code. It looks like this:

```
boardapp://auth?code=9b87c897-f391-41c1-603d-ed06f4a1e46c
```

The application should extract the value of the authorization code and use it to recover the access token and apiEndpoint with a call to token.json (like we saw in the login/password section of this document).

The last URL in the web page is irrelevant, but if you are curious, it will be

```
https://digitalcrew.teamwork.com/launchpad/saml/auth?appAuth=true&redirect_uri=boardapp%3A%2F%2Fauth&samlauth=verylonghexadecimalcode
```

The visible content of this web page shows “Login successful” and some images.

## Initial URLs

This section presents the URLs for each of the three authentication methods. It may be useful if you want to present a native screen and jump to one of those three authentication methods directly.

### Log in with login and password

The login and password fields are directly available on the web login page. The URLs after that are the accounts.json, login.json that you saw in the login and password section of this document. The last page shows "Login successful" and invokes the custom scheme.

### Log in with Google

When we click Log in with Google it loads this URL

```
https://tw-auth.teamwork.com/launchpad/googleSSO/start?appLoginRedirectURI=tw-mobile%3A%2F%2Fauth&appLoginScope=&source=ios&product=projects
```

That is

```
https://tw-auth.teamwork.com/launchpad/googleSSO/start?
appLoginRedirectURI=potatoapp%3A%2F%2Fauth
&appLoginScope=
&source=ios
&product=projects
```

### Log in with SSO

```
https://digitalcrew.teamwork.com/launchpad/saml/start?
appAuth=true
&redirect_uri=boardapp%3A%2F%2Fauth
&scope=
```

# Pretty printing JSON

There are several tools you can use to pretty print JSON in the terminal.

```bash
echo '{"foo": "bar"}' | python -m json.tool

easy_install Pygments
echo '{"foo": "bar"}' | python -m json.tool | pygmentize -g

brew install jq
echo -n '{ "a" : {} }' | jq
```