You pass in `username`, `password` from the browser to the Server.

The server never stores the `password` in a database as is. There is an encryption key (symmetric key) that encrypts the `passwords` before saving it into the database.

Anyways, in basic authentication the client sends a `base64(username:password)` to the server. The server verifies if the `base64` version of the username and password sent matches the one that is already stored in the database.

If it matches, the server creates a `SessionID` and returns it to the user. Note that this `SessionID` is generated psuedo-randomly with hash and other such things. (For security, Some Jetty example in Web Application Security book).

Anyways, this `SessionID` is then sent back to the client by setting a **Cookie**. Something like this (other parameters are for security, we will come back to it later.) - 
>```Set-Cookie: SessionID=asdkeqneA3Adlkj; Expires=Fri, 29-Jul-2011 19:34:01 GMT; Secure; HttpOnly```

For every subsequent request that the client(browser) makes, this cookie is sent along with it so that the server knows who is asking for data.

Logging out is pretty easy. The server just invalidates the `SessionID` such that it is no longer valid.