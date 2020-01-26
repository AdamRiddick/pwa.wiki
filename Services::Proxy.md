## Description

The proxy project is used to securely serve the progressive web-app that constitutes the applications user interface, and to securely proxy requests to the domains APIs.

## Secure PWA

OAuth2.0 ([See](https://oauth.net/2/)) operates as an industry accepted standard in authorization, and has been built on using OIDC ([See](https://openid.net/connect/)) to also offer authentication of a user. Its the current de facto standard for auth.

While it offers a lot in terms of securing an application from unauthenticated and unauthorized access, it cannot be assumed that it covers every base and applications must do enough to secure the mechanisms within. The key being tokens.

There are many resource on this on the web, but the accepted conjecture is that tokens are not secure in a browser - XSS is a concern, even where a solid CSP is in use.

The conclusion: Keep the tokens out of the browser. But how then, do we handle authentication?

We do it in a way we have more protections, but using the same mechanisms a MVC site would use, using concepts such as same-site cookies to offer greater protection.

The building blocks of this application are;

* ASP.Net Core application on the server side for authentication & session management, on top of proxying requests to API's and serving the PWA form static content.
* PWA - which is the UI of our application and documented at: [Projects - PWA](https://github.com/AdamRiddick/pwa/wiki/Services::PWA)

The idea is simple - accessing this hosted application servers our PWA after authenticating and authorizing the end-user. Any requests the PWA makes are routed through the server-side proxy application, which again authenticates and authorizes the request before proceeding.

## Notes

While this is designed to reduce the security problem of holding tokens in a browser, XSS remains a concern.