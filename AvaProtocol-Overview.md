# AvaProtocol Overview

AvaProtocol is the secure protocol behind AvaProxy. It is built to keep your connection safe and private, to get past internet censorship, and to stay fast on every device. This page explains how it does that. It covers AvaProxy 0.10 and later.

## What AvaProtocol is

AvaProtocol is the protocol that AvaProxy apps and servers use to talk to each other. It encrypts all traffic between your device and the AvaProxy server. It then travels over one of several transport types, which decide how the traffic looks on the network. The transport types are described on their own page: [AvaProxy Transport Types Explained](AvaProxy-Transport-Types-Explained).

```mermaid
flowchart LR
    A[Your apps] --> B[AvaProxy app]
    B -- "Encrypted with AvaProtocol,<br/>carried by a transport type" --> C[AvaProxy server]
    C --> D[Websites and services]
```

## How the connection stays safe

**Authenticated encryption.** All traffic is protected with modern authenticated encryption (AEAD). It hides the content, and it also detects any change to the data on the way. A changed packet is rejected.

**Fresh keys for each session.** Each time the app signs in to the server, both sides create new session keys with an ephemeral key exchange (ECDH on the P-256 curve). The temporary keys are thrown away after use. This gives forward secrecy: if a long-term key leaks later, recorded traffic from earlier sessions still cannot be decrypted with it.

**The app checks the server.** Each access key carries the public key of its server. The app only accepts a server that can prove it holds the matching private key. A fake server cannot pass this check.

**Protection against replayed traffic.** Someone may record traffic and send it again later. The server recognizes these repeated requests and does not act on them.

**A clock check.** Requests carry the time they were made. The server refuses requests whose time is more than five minutes away from its own clock. If your device clock is wrong, the app corrects for the difference by itself.

## Layers of encryption

Every step of a connection is encrypted, not only your traffic.

- **The access key.** It reaches you directly from the server admin, and the key itself is never sent over the network. The app's first sign-in message is encrypted with keys made from it, so only the right server can read it.
- **Signing in.** Signing in and opening each new connection have their own layer of encryption, AES-GCM with a 256-bit key. After the key exchange, its keys come from the secret that the app and the server have just agreed on. They are tied to everything exchanged during the sign-in (HKDF-SHA256).
- **Your traffic.** Your traffic uses the cipher picked for your device. Each direction has its own key, and each new connection gets fresh keys.
- **The server's own key.** The server keeps its private key encrypted on disk.

```mermaid
flowchart TD
    K["Access key<br/>(shared with you directly)"] --> S["Sign-in<br/>encrypted with keys from the access key"]
    P["Server's public key<br/>(inside the access key)"] --> X
    S --> X["Key exchange<br/>the app checks the real server<br/>and fresh session keys are made"]
    X --> T["Your traffic<br/>encrypted with the cipher picked for your device"]
```

## If an access key leaks

An access key is a secret, like a password. Share it only with the person it is for.

If someone gets a copy of your access key, they can use that account on the server. They still cannot read your traffic or the traffic of other users, because they do not have the server's private key. Putting themselves between you and the server (a man-in-the-middle attack) fails.

To fix a leaked key, the server admin deletes it and shares a new one. Access keys can also have an expiry date.

The server admin can also replace the server's own key pair. This takes effect at once. Every access key shared before that stops working, and the admin must share new ones. Users who are connected right now may stay connected for a while, until their app needs to sign in again.

## Getting past censorship

AvaProtocol is designed to be hard to recognize. It sends no fixed header or version number in the clear, and its encrypted parts look random.

Packets also vary in size. Random padding changes each packet's size a little, so the same data does not always give the same size.

AvaProxy also offers several transport types. Some wrap the traffic in TLS, the same layer that HTTPS websites use. Others run behind an ordinary web server on shared hosting. The app tries the transports your server supports and uses the first one that works. See [AvaProxy Transport Types Explained](AvaProxy-Transport-Types-Explained).

A UDP-based transport and a QUIC transport are planned. They are not available yet. UDP traffic from your apps, such as games and calls, is already carried over the current transports.

## Why several ciphers

AvaProtocol supports four authenticated ciphers:

- AES-GCM with a 256-bit key
- ChaCha20-Poly1305
- AES-GCM with a 128-bit key
- AES-CCM

The app picks the cipher that suits the device. On devices whose processor has no hardware support for AES, it prefers ChaCha20-Poly1305, which is fast in software. On other devices, it prefers AES-GCM with a 256-bit key.

There are three reasons to support more than one cipher:

- **Speed on every device.** Each device gets a cipher that runs fast on its hardware.
- **Room to react.** The server admin can turn off a cipher for traffic, for example if a weakness is found in it. This takes effect after a server restart. Clients that use another cipher keep working. Clients that were using the turned-off cipher need a new access key.
- **Only authenticated ciphers.** Both the app and the server accept only authenticated (AEAD) ciphers. If no such cipher is available, the app refuses to connect.

## Speed

AvaProtocol tries to add as little cost as possible:

- **The right cipher for the hardware.** As described above, each device uses a cipher that is fast on it.
- **Small overhead per packet.** Each packet adds only a little extra data: an authentication tag, a small header and some padding.
- **Cheap new connections.** The full key exchange runs once when the app signs in. Opening more connections after that does not repeat it.

The transport type also affects speed. Direct TCP is the fastest. Transports that add TLS or work through a web server add some overhead. See [AvaProxy Transport Types Explained](AvaProxy-Transport-Types-Explained).

## Privacy

**What others on the network see.** Your internet provider, or anyone else on the path, sees that you connect to the server. They see how much data passes and when. They do not see the content or the sites you visit through AvaProxy, because that traffic is encrypted. Apps you leave out of the VPN are not covered.

**What the server operator can see.** The server connects to websites and services on your behalf. So it sees your IP address, which addresses or site names it connects to for you, and how much data you use. It can also see content that is not encrypted by itself, such as plain HTTP pages. Content that is itself encrypted, such as HTTPS websites, stays encrypted between your app and the website. How AvaProxy handles logging is described in the [Privacy Policy](Privacy-Policy).

Use servers run by people you trust.

**Censorship, not anonymity.** AvaProxy gets you past internet censorship. It does not make you anonymous to the websites and online services you use. They see the server's address instead of yours, but your accounts, sign-ins and cookies still can tell them who you are, for that you can use incognito or private browsing.

**What clients cannot reach.** The server refuses to connect a client to private, local or internal network addresses. It also refuses the server machine's own addresses. This keeps users out of the server's private network and local services.

## Reporting security issues

If you find a security issue, please report it privately, not in public issues or discussions. Use GitHub's private vulnerability reporting on the AvaProxy repository: open its Security tab and choose "Report a vulnerability". [Report a vulnerability](https://github.com/avashield/AvaProxy/security/advisories/new)
