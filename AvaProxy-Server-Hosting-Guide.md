The **AvaProxy Server for Hostings** is designed to run in shared hosting environments that support **ASP.NET Core applications**—making it an affordable and accessible way to deploy proxy servers.

---

## ✅ Requirements

- A shared hosting provider that supports:
  - ASP.NET Core (.NET 9.0 or newer)
  - Deployment via FTP, WebDeploy, or control panel
- AvaProxy Server Hosting build (get it from [Releases](https://github.com/avashield/AvaProxy/releases))
- If your hosting environment uses **IIS**, deploy **AvaProxy-ServerHosted-portable.zip**. IIS does not support single-file deployments.

---

## 🧭 Installation Overview

The process is essentially the same as deploying any ASP.NET Core app to a shared host.

You can even ask ChatGPT:

> *"What are the step-by-step instructions to install AvaProxy Server for Hosting as an ASP.NET Core application in my shared hosting server? My server name is `<your-server-name>`"*

That said, here’s a polished version of the steps ChatGPT provided (cleaned and updated):

---

## 📦 Step-by-Step Guide

### 1. **Download the AvaProxy Server Hosting Prebuilt Deployment**
- Get the latest release from:  
  👉 [GitHub Releases](https://github.com/avashield/AvaProxy/releases)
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
  🔹 *While not required, enabling WebSockets improves connection performance*

### 5. **Configure the SSL (HTTPS) [Recommended]**
- AvaProxy already encrypts and secures the data that's why this is optional.
- This is **not essential** for AvaProxy Server to function, but if you want to enable **SSL for added security**, you need to configure it in your hosting environment.
- Some hosting providers may **force HTTPS** by default. If that's the case and you still want to allow access over plain HTTP as well, you should **disable the "HTTPS Only" option** in your control panel (if available).
- Having HTTPS support is a good idea for **privacy and encryption**, especially if you expect public users to connect through your proxy.

### 6. **Start the Application**
- Most hosts automatically start ASP.NET Core apps upon deployment
- Otherwise, use your host’s **Start/Restart** button or control panel feature

---

## 🌍 Supported Hosting Platforms

✅ Tested:
- Azure App Services (Windows or Linux)
- Plesk Panel with Windows Hosting

🔎 Not Yet Tested (but likely compatible):
- AWS Elastic Beanstalk (.NET Core)
- HostGator, GoDaddy (with ASP.NET Core support)
- Any provider that supports ASP.NET Core deployment

---

## ✅ After Installation

Once deployed:
- Visit your server’s public URL to verify it’s working
- Connect to it from the **AvaProxy Client** and enjoy a fast, encrypted, censorship-resistant proxy connection

---

🛠️ *Need help? Join the [Discussions](https://github.com/avashield/AvaProxy/discussions) to ask questions or share tips with the community!*
