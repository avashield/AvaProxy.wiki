The **AvaProxy Server for Hostings** is designed to run in shared hosting environments that support **ASP.NET Core applications**—making it an affordable and accessible way to deploy proxy servers.

---

## Requirements

- A shared hosting provider that supports:
  - ASP.NET Core applications
  - Deployment via FTP, WebDeploy, or control panel
- The Windows and Linux packages include the .NET runtime. Only the portable package needs the ASP.NET Core Runtime 10.0 or newer on the host.
- AvaProxy Server Hosting build (get it from [Releases](https://github.com/avashield/AvaProxy/releases))
- If your hosting environment uses **IIS**, deploy **AvaProxy-ServerHosted-portable.zip**. IIS does not support single-file deployments.

---

## Installation Overview

The process is essentially the same as deploying any ASP.NET Core app to a shared host.

---

## Step-by-Step Guide

### 1. **Download the AvaProxy Server Hosting Prebuilt Deployment**
- Get the latest release from:  
  [GitHub Releases](https://github.com/avashield/AvaProxy/releases)
- For **IIS-based hosting** (including many Windows shared hosts), use **AvaProxy-ServerHosted-portable.zip** only.

### 2. **Upload to Your Hosting Provider**
- Use **FTP**, **File Manager**, or **WebDeploy** (depending on your host)
- Upload the **contents** of the published folder (not the folder itself) to your `wwwroot` or designated app directory

### 3. **Configure Startup File (if needed)**
- Some hosts require a `web.config` or manual start command
  - Manual start command (if needed): `dotnet AvaServer.Hosted.dll`
- AvaProxy includes a default `web.config` in the hosting package

### 4. **Enable WebSockets**
- Ensure **WebSockets** are enabled in your hosting plan
- If unsure, contact your hosting provider for assistance  
  *While not required, enabling WebSockets improves connection performance*

### 5. **Configure the SSL (HTTPS) [Recommended]**
- AvaProxy encrypts your data itself, so HTTPS is optional. Turning it on adds another layer of encryption and makes the connection look like a normal website.
- Some hosting providers may **force HTTPS** by default. If that's the case and you still want to allow access over plain HTTP as well, you should **disable the "HTTPS Only" option** in your control panel (if available).
### 6. **Start the Application**
- Most hosts automatically start ASP.NET Core apps upon deployment
- Otherwise, use your host’s **Start/Restart** button or control panel feature

---

## Supported Hosting Platforms

Tested on:
- Azure App Services (Windows or Linux)
- Plesk Panel with Windows Hosting

Also works with any host that supports ASP.NET Core.

---

## After Installation

Once deployed:
- Visit your server’s public URL to verify it’s working
- Connect to it from the **AvaProxy Client** and enjoy a fast, encrypted, censorship-resistant proxy connection

---

*Need help? Join the [Discussions](https://github.com/avashield/AvaProxy/discussions) to ask questions or share tips with the community!*
