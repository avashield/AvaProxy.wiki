# How to Create Proxy Servers with AvaProxy

Thank you for your interest in helping **spread digital freedom** by setting up an **AvaProxy Server**. Whether you’re hosting for friends, family, or the broader community, AvaProxy makes it easy to deploy a secure, censorship-resistant proxy server.

---

## Prerequisites

To get started, make sure you have:

- **Windows and Linux packages:** nothing else. They include everything they need.
- **Portable packages:** the [.NET Runtime](https://dotnet.microsoft.com/en-us/download) 10.0 or newer. On shared hosting, this means support for ASP.NET Core 10.0.

---

## Choosing the Right AvaProxy Server Type

AvaProxy offers two server variants to match different hosting environments:

### 1. **AvaProxy Server for Hostings**
Designed for **shared or managed hosting** platforms that support ASP.NET applications.

> Refer to the [Hosting Installation Guide](https://github.com/avashield/AvaProxy/wiki/AvaProxy-Server-Hosting-Guide)
### 2. **AvaProxy Server for VPS**
Built for **VPS or dedicated server environments** where you have full control over the OS and runtime.

> Refer to the [VPS Installation Guide](https://github.com/avashield/AvaProxy/wiki/AvaProxy-Server-VPS-Guide)

---

## When to Choose AvaProxy Server for Hostings

The **Hosting** version is ideal if:

- You’re using a **shared hosting provider**
- Your host supports **ASP.NET Core apps**
- You want a **low-cost** or even **free-tier** way to run a server  
- You prefer not to manage system-level configurations
- If your host uses **IIS**, you should deploy **AvaProxy-ServerHosted-portable.zip** instead of a platform specific package

Supported environments include (but not limited to):  
- **Azure App Services**  
- **AWS Elastic Beanstalk** (for .NET Core)  
- **Plesk with Windows hosting plans**  
- Any **ASP.NET-capable shared host**

---

## When to Choose AvaProxy Server for VPS

The **VPS** version is best if you:

- Have a **Virtual Private Server**, dedicated machine, or cloud VM  
- Want **full control** over the server configuration  
- Need **custom routing rules** or firewall settings
- Plan to run **multiple AvaProxy Server instances**  
- Prefer to host **privately or at scale** without relying on shared services

Suitable for environments like:  
- **DigitalOcean**, **Linode**, **Vultr**, etc.  
- **AWS EC2**, **Google Cloud Compute Engine**, **Azure Virtual Machines**  
- Self-hosted or **on-premise machines**

Because you control the OS, you can configure more advanced features, run AvaProxy alongside other apps, or tweak performance and security settings to your liking.

---

*More detailed instructions (including setup, configuration, and deployment tips) coming soon...*