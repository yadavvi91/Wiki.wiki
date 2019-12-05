As mentioned in this [answer](https://askubuntu.com/a/785067), PGP can be thought of as a car, whereas RSA is the engine and OpenPGP is the design of the car.

SSH is a whole different beast in and of itself.

---

TLS uses both Diffie-Helman key exchange and other things symmetric cryptography. There is more description about TLS in these MSDN blogs Crypto Primer [Part I](https://blogs.msdn.microsoft.com/plankytronixx/2010/10/22/crypto-primer-understanding-encryption-publicprivate-key-signatures-and-certificates/), [Part II](https://blogs.msdn.microsoft.com/plankytronixx/2010/10/28/crypto-primer-how-does-ssl-work/)

---

### History

> **NOTE:** Whatever I am mentioning below, is paraphrased from [The Code Book](https://en.wikipedia.org/wiki/The_Code_Book) by [Simon Singh](https://en.wikipedia.org/wiki/Simon_Singh)

**Diffie-Hellman key exchange** algorithm was first thought of as a way to exchange secret keys between **Alice** and **Bob** without **Eve** eavesdropping on the conversation. However, the term symmetric-asymmetric encryption was coined after that.

The problem with **Diffie-Hellman** was, if either **Alice** or **Bob** were offline, they couldn't communicate with each other, because the secret symmetric key needed to encrypt-decrypt could only be created when both **Alice** and **Bob** were online. This was good for certain kind of communications. However, it wasn't very useful for things like E-Mails. Both **Alice** and **Bob** could be in different timezones and it would be very difficult for both of them to be available at the same time.

To solve this problem, **Diffie** came up with **asymmetric cryptographic algorithm**. In a regular old school communication a single secret key would be used to both encrypt and decrypt (i.e. **symmetric**). However, with **asymmetric** encryption, Diffie thought of 2 keys -- public - which would be available to everybody and - private - which would be only available to the user. This **public** key is shared with everyone who wants to communicate with the user. They encrypt with users' **public** key and only that user would be able to decrypt it using his or her own **private** key.

(This solved the E-Mail problem, because Bob could encrypt an email with Alice's public key and send it to Alice. Since only Alice has her private key, only she can open it.)

However, the trio of Diffie, Hellman and Merkle weren't able to come up with the functions needed for asymmetric encryption. A new trio Ronald Rivest, Adi Shamir and Leonard Adleman were the ones who came up with these oneway functions. The algorithm thus developed was called - RSA.

(**NOTE:** Public Key cryptography was independently developed by British Intelligence agency GCHQ, however, this wasn't made public till 1997)

(**NOTE:** In TLS/SSL we use both Diffie-Helman key exchange and RSA (asymmetric cryptography), why? - [for forward secrecy, read more here](https://crypto.stackexchange.com/questions/31291/why-use-diffie-hellman-key-exchange-over-rsa-or-any-public-key-encryption))

---

PGP is its own world, SSH is used for remote sessions and OpenSSL is used for TLS/SSL encryption i.e. HTTPS for websites.

---

There are two different ways in which the public keys are available - [Public Key Infrastructure (PKI)](https://en.wikipedia.org/wiki/Public_key_infrastructure)) and [Web of Trust](https://en.wikipedia.org/wiki/Web_of_trust).

TLS uses PKI, whereas keys for PGP use Web of Trust.

---

