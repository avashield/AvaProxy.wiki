## What is AvaProxy?

AvaProxy is a **modern, secure, and family-safe proxy solution** built from the ground up to provide:

* Privacy and security
* Simple setup on affordable hosting
* Cross-platform support (mobile & desktop)
* **family-safe browsing** powered by DNS filtering

With AvaProxy you can run your **own private proxy servers** or connect to servers shared by trusted providers.

---

## Download AvaProxy (Free)

To use a proxy, you need the **AvaProxy Client** app. It’s available on both **mobile** and **desktop**.

* [Download AvaProxy from Google Play](https://play.google.com/store/apps/details?id=com.avashield.avaproxy.client)
* [Download AvaProxy for Windows Desktop](https://github.com/avashield/AvaProxy/releases/latest)

Once installed, you can either connect to existing servers or host your own.

---

## Use Existing AvaProxy Servers

If someone shared a server with you (or you created one earlier), you can add it directly in the app.

A server link looks like this: `ava://server.com:000/ava?secret=abcd`

Steps:

1. In the AvaProxy app, tap **Add Server**.
2. Paste the server URI.
3. Ensure the format is correct.
4. The app will check the server’s availability.

If everything is working, the server will be added and ready to use.

<img width="400" alt="" src="https://github.com/user-attachments/assets/cad1ff33-e59f-4aa8-8eda-1ffb248d047f" />

---

## Create AvaProxy Servers on Shared Hosting

Yes! — you can host **your own AvaProxy server** on cheap shared hosting!

### Choosing a Hosting Provider

Your hosting must support:

* **ASP.NET Core Runtime 10.0** (required)
That's all you need!

Other notes:

* Subdomains are supported.
* Works on **Windows and Linux hosting**.

  * Most Linux hosts don’t come with .NET preinstalled, so you may need to ask your provider to install it.

---

### Configure Your Hosting Provider

Minimal setup is required, but here are recommended settings:

* **Enable WebSockets** → Strongly recommended for best performance.
* **HTTPS** → Optional, but nice to have.
* **Disable forced HTTPS redirect** → Only if you want to allow plain HTTP. This option is on by default on most providers including Azure App Services.
  * Don’t worry about plain HTTP, AvaProxy always encrypts data transfers even over plain HTTP.

---

### Download AvaProxy Server

Download the server package from here:

* [Download AvaProxy-ServerHosted](https://github.com/avashield/AvaProxy/releases/latest)

Look for the file named: `AvaProxy-ServerHosted-*`

If your hosting provider uses **IIS**, download **AvaProxy-ServerHosted-portable.zip**. IIS does not support single-file deployments.

---

### Install the AvaProxy Server

1. Unzip the downloaded package.
2. Copy all files to your hosting **root directory**.

   * Example: `/wwwroot/` (depends on your provider).
3. Do not create extra folders unless required by your host.

That’s it — the server is now installed!

---

## AvaProxy Server Admin UI

Once installed, open the Admin UI in your browser:

```
https://ava.yourdomain.com
```

(or `http://` if you didn’t enable HTTPS).

### Configure the Server via Admin UI

If you see the AvaProxy Admin screen, the installation was successful.

From here you can add users and manage shared secrets.

[Read the full Admin UI setup guide](https://github.com/avashield/AvaProxy/wiki/AvaProxy-Server-Admin-UI-Setup-Guide)

<img width="1195" alt="" src="https://github.com/user-attachments/assets/4745e1bc-61d5-42e9-8535-cba8b572e054" />

---

## Congratulations!

Your server is now running.

Next steps:

1. Copy the generated **server secret key**.
2. Open AvaProxy Client and add the server using that key.
3. Connect and enjoy your **private secure proxy**.

---

Tip: You can run multiple users for family, friends, or teams — all managed from one Admin UI.