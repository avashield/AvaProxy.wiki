AvaProxy uses its own **Ava Protocol** to securely encrypt and transmit data between the client and server. The *transport type* is the underlying channel that carries this encrypted traffic — think of it as the road the data travels on.

Choosing the right transport type depends on **where your server is hosted** and **what your network or ISP allows**.


## How It Works

Every transport type carries **Ava Protocol traffic**, which is always encrypted and secured by design. Some transport types add an **additional TLS layer** on top, making the connection look like ordinary HTTPS traffic to outside observers.


## Transport Types by Server Version

AvaProxy comes in two server versions, each with its own set of supported transport types:

| Version | Best For |
|---|---|
| **Dedicated** | VPS, virtual machines, home computers — full OS control |
| **Hosted** | Shared hosting environments (e.g. IIS, Azure, Plesk) |


---
---

## Dedicated Server Transport Types

> Applies to the **AvaProxy Dedicated Server** — installed on a VPS, virtual machine, or home computer.
> See also: [AvaProxy Server VPS Guide](AvaProxy-Server-VPS-Guide)

---

### Direct TCP &nbsp;·&nbsp; `Dedicated`

> **The fastest transport type.**

Direct, bare communication using the Ava Protocol over a plain TCP connection. No additional protocol layers or encryption overhead beyond the Ava Protocol itself.

| | |
|---|---|
| **Speed** | ⭐⭐⭐⭐⭐ Fastest |
| **Disguise** | Looks like raw TCP traffic |
| **Extra encryption** | Ava Protocol only |
| **Best for** | Networks with no filtering or restrictions |

**Choose this when** your network is open and you want maximum performance.

---

### Direct HTTPS &nbsp;·&nbsp; `Dedicated`

> **Fast connection with an extra TLS security layer.**

Wraps Ava Protocol traffic inside a standard TLS (HTTPS) connection. To outside observers — ISPs, firewalls, deep-packet inspection tools — it looks like an ordinary HTTPS web server. The TLS certificate is issued under a configurable **Root Domain Name**, making the server appear as a legitimate website.

| | |
|---|---|
| **Speed** | ⭐⭐⭐⭐ Fast |
| **Disguise** | Looks like a normal HTTPS server |
| **Extra encryption** | TLS on top of Ava Protocol |
| **Best for** | Networks that monitor or filter traffic |

**Choose this when** you want an added security layer or your traffic needs to blend in with regular HTTPS traffic.

---
---

## Hosted Server Transport Types

> Applies to the **AvaProxy Hosted Server** — deployed on shared or managed hosting.
> See also: [AvaProxy Server Hosting Guide](AvaProxy-Server-Hosting-Guide)

Hosted transport types work through standard HTTP/HTTPS endpoints, making AvaProxy compatible with virtually any hosting provider that supports ASP.NET Core.

---

### Hosted HTTPS WebSocket &nbsp;·&nbsp; `Hosted` &nbsp;·&nbsp; Recommended

> **The best option for hosted environments.**

Adds TLS encryption on top of Ava Protocol and establishes a **WebSocket** connection for fast, full-duplex (bidirectional) data transfer. The connection is disguised as ordinary HTTPS traffic.

| | |
|---|---|
| **Speed** | ⭐⭐⭐⭐ Fast |
| **Disguise** | Looks like a normal HTTPS server |
| **Extra encryption** | TLS on top of Ava Protocol |
| **Requires WebSockets** | Yes |
| **Best for** | Most hosted environments — start here |

**Choose this when** your hosting provider supports WebSockets (most modern providers do).

---

### Hosted HTTPS &nbsp;·&nbsp; `Hosted`

> **Reliable fallback when WebSockets are unavailable.**

Same as Hosted HTTPS WebSocket but uses standard HTTP request/response cycles instead of a persistent WebSocket connection. Slightly less efficient for data streaming.

| | |
|---|---|
| **Speed** | ⭐⭐⭐ Good |
| **Disguise** | Looks like a normal HTTPS server |
| **Extra encryption** | TLS on top of Ava Protocol |
| **Requires WebSockets** | No |
| **Best for** | Hosting providers that do not support WebSockets |

**Choose this when** your hosting plan does not include WebSocket support.

---

### Hosted HTTP WebSocket &nbsp;·&nbsp; `Hosted`

> **WebSocket speed without TLS overhead.**

Similar to Hosted HTTPS WebSocket but without the additional TLS layer. Ava Protocol is still fully encrypted — the outer connection travels over plain HTTP. Useful in environments where TLS connections are throttled or blocked.

| | |
|---|---|
| **Speed** | ⭐⭐⭐⭐ Fast |
| **Disguise** | Looks like plain HTTP traffic |
| **Extra encryption** | Ava Protocol only |
| **Requires WebSockets** | Yes |
| **Best for** | Networks or ISPs that block or throttle TLS/HTTPS connections |

**Choose this when** TLS connections are restricted in your network or country, but WebSockets are available.

---

### Hosted HTTP &nbsp;·&nbsp; `Hosted`

> **The most compatible transport type — works almost everywhere.**

Ava Protocol over plain HTTP with no WebSocket requirement. Uses **HTTP long-polling** for sending and receiving data, keeping the connection open for as long as possible to simulate a continuous data stream.

| | |
|---|---|
| **Speed** | ⭐⭐ Slower |
| **Disguise** | Looks like plain HTTP traffic |
| **Extra encryption** | Ava Protocol only |
| **Requires WebSockets** | No |
| **Best for** | Maximum compatibility when nothing else works |

**Limitation:** Because this transport relies on long-running HTTP requests, it may not work on networks or ISPs that actively block or time out large or long-duration downloads and uploads.

**Choose this as a last resort** when TLS is blocked *and* WebSockets are unavailable.

---
---

## Quick Comparison

| Transport | Server Type | Speed | TLS Layer | WebSocket | Works When... |
|---|---|---|---|---|---|
| **Direct TCP** | Dedicated | ⭐⭐⭐⭐⭐ | No | No | Network has no restrictions |
| **Direct HTTPS** | Dedicated | ⭐⭐⭐⭐ | Yes | No | Traffic monitoring / filtering |
| **Hosted HTTPS WS** | Hosted | ⭐⭐⭐⭐ | Yes | Yes | Standard hosting (recommended) |
| **Hosted HTTPS** | Hosted | ⭐⭐⭐ | Yes | No | No WebSocket support |
| **Hosted HTTP WS** | Hosted | ⭐⭐⭐⭐ | No | Yes | TLS is blocked |
| **Hosted HTTP** | Hosted | ⭐⭐ | No | No | TLS + WebSockets both blocked |


## A Note on Security

All transport types are **secure**. The **Ava Protocol** always encrypts your traffic end-to-end, regardless of which transport you choose. Transport types that add TLS simply provide an **extra layer of encryption** and make your traffic harder to distinguish from normal web browsing.


*Need help choosing? Join the [Discussions](https://github.com/avashield/AvaProxy/discussions) to get advice from the community.*
