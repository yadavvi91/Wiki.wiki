You pass in `username`, `password` from the browser to the Server.

The server never stores the `password` in a database as is. There is an encryption key (symmetric key) that encrypts the `passwords` before saving it into the database.

Anyways, in basic authentication the client sends a `base64(username:password)` to the server. The server verifies if the `base64` version of the username and password sent matches the one that is already stored in the database.

If it matches, the server creates a `SessionID` and returns it to the user. Note that this `SessionID` is generated psuedo-randomly with hash and other such things. (For security, Some Jetty example in Web Application Security book).

Anyways, this `SessionID` is then sent back to the client by setting a **Cookie**. Something like this (other parameters are for security, we will come back to it later.) - 
>```Set-Cookie: SessionID=asdkeqneA3Adlkj; Expires=Fri, 29-Jul-2011 19:34:01 GMT; Secure; HttpOnly```

For every subsequent request that the client(browser) makes, this cookie is sent along with it so that the server knows who is asking for data.

Logging out is pretty easy. The server just invalidates the `SessionID` such that it is no longer valid.

---

The reason for using cookies in Web Authentication is that it has to be secured against being accessed by other sites. However, there is no such constraint for Mobile apps as their data is sandboxed (read somewhere, don't remember where - [This](https://www.socialmediatoday.com/content/cookies-mobile-do-they-exist) was it). Hence rather than using **Cookie** people try to use **Tokens**.

---

How does this `Basic Authentication` (??) stuff mentioned above work in a mobile app as we aren't going to use cookies?

This is an example where the `<username, password>` combo is converted into a **JWT** rather than a session ID stored in a cookie.

(There is some description about Implicit/Explicit authentication - https://leastprivilege.com/2015/04/01/implicit-vs-explicit-authentication-in-browser-based-applications/ , https://stackoverflow.com/a/34842255 - might be tangential but here it is.)

The JWT token response might look something like this -

```HTTP
GET /resource HTTP/1.1
Host: server.example.com
Authorization: Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ
```

---

**NOTE:** We don't use `Basic Authentication` when there is a user login involved because it shows a very ugly screen like this (it is usually used when we want to authenticate an API endpoint over TLS) -
![Basic Auth](https://www.acunetix.com/wp-content/uploads/2016/08/image01.png)

**NOTE:** There is also something known as `.htaccess/.htpasswd` which also uses Basic Auth. Read more here - [Setup HTTP Basic Auth on Nginx](https://www.acunetix.com/blog/articles/http-authentication-basic-authentication-nginx/)

---

Mobile API security - 
* https://mobile-security.gitbook.io/mobile-security-testing-guide/0x04e-testing-authentication-and-session-management
* https://stormpath.com/blog/the-ultimate-guide-to-mobile-api-security
* https://stormpath.com/blog/build-user-authentication-for-android-app
* https://stormpath.com/blog/tutorial-build-rest-api-mobile-apps-using-node-js
* https://developer.okta.com/books/api-security/

---
