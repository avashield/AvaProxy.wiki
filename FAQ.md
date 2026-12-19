# Frequently Asked Questions

- [General](#general)
- [Using the app](#using-the-app)
- [Fixing problems](#fixing-problems)
- [Running a server](#running-a-server)

---

## General

### What is AvaProxy?

AvaProxy has two parts: an app for your phone or computer, and a server that the app connects to. Your internet traffic goes through the server, encrypted, so you can open websites and apps that are blocked on your network.

### Is it a VPN or a proxy?

Both, and you choose in the settings.

- **VPN: System Wide** sends the traffic of the whole device through AvaProxy.
- **HTTP Proxy** is only used by the apps you set up to use it. The rest of the device connects as usual.

If you are not sure, use the VPN mode.

### Is it free?

The app is free.

The server software is free to use today. We plan to offer paid plans for server owners who need more access keys. Your hosting company charges you separately for the hosting.

### Which devices does it work on?

- Android 8.0 or newer. [Get it on Google Play](https://play.google.com/store/apps/details?id=com.avashield.avaproxy.client)
- Windows 10 (version 1809) or newer. [Download from GitHub](https://github.com/avashield/AvaProxy/releases/latest)

iPhone, iPad and Mac versions are planned.

### Do I need my own server?

You need access to at least one server. Someone you trust can share theirs with you, or you can set up your own. See [How to Create Proxy Servers](How-to-Create-Proxy-Servers).

### Does AvaProxy keep a history of the websites I visit?

No. Neither the app nor the server keeps a browsing history.

The server does save an error log, which helps its owner fix problems. When the server fails to reach a website, the address of that website can appear in this log.

### Why are some websites blocked?

AvaProxy blocks adult websites, on both Android and Windows. It does this with family-safe DNS services such as Cloudflare for Families. The filter is always on, and neither users nor server owners can turn it off.

Your server tests six of these services and uses the fastest one that works. Most of them block more than adult websites:

- **Cloudflare for Families**: malware and phishing
- **CleanBrowsing**: malware and phishing
- **OpenDNS FamilyShield**: mainly adult websites
- **AdGuard**: ads and trackers
- **Control D**: malware, ads, trackers, and websites about drugs and alcohol
- **DNS4EU**: malware, phishing, and websites about drugs and violence

Sometimes a normal website is blocked by mistake. If your server uses Cloudflare, you can [report it to Cloudflare](https://radar.cloudflare.com/categorization-feedback/). Server owners can see which service is active in the DNS settings of the Admin UI.

On Android, the app can tell you when a website is blocked. The option is in the settings: **Notify when a website is blocked**.

---

## Using the app

### How do I add a server?

Ask the server owner for an access key. It is a link that starts with `ava://` or `https://share.avaproxy.com/`. Tap **Add Server** and paste it. If the link has a password, the app asks for it, so get the password from the owner too.

For more about the app, see the [Client Usage Guide](Client-Usage-Guide).

### Can I use one access key on two devices?

Not at the same time. Each key works on one device at a time, so ask the server owner for a separate key for each device.

To move a key to another device, disconnect the first one and wait an hour.

### Can I share my server with someone else?

Yes, the app can create a link to share. But the link contains your own key, and only one of you can be connected at a time. It is better to ask the server owner for a new key for the other person.

### Why does the Windows app ask for administrator permission?

Windows requires it for the VPN mode, which handles the traffic of the whole computer.

---

## Fixing problems

### It says the access key is in use on another device

The key was used on another device, now or in the last hour. Disconnect that device, wait an hour and try again. If you don't know the other device, ask the server owner for a new key.

### It says the access key has expired or is out of date

Ask the server owner for a new key. This can happen when the key reaches its end date, or after the owner updates the server or changes its settings.

### It says I have exceeded the data cap

The server owner set a limit on how much data your key can use, and you have reached it. Only the owner can raise it.

### It connects on Android, but nothing opens

Check the **Private DNS** setting of your phone. If it is set to a specific provider, the internet stops working while AvaProxy is connected. Search for "Private DNS" in the phone settings and choose **Automatic**.

### It disconnects when I open another VPN app

Only one VPN can be on at a time. Turn the other one off. If AvaProxy still can't connect, check that **Always-on VPN** is off for the other app in the phone settings.

### Where can I get help?

Ask in the [Discussions](https://github.com/avashield/AvaProxy/discussions), or in the [Persian Discussions](https://github.com/avashield/AvaProxy-fa/discussions). These pages are public, so never post your access key there.

---

## Running a server

### Which server version should I use?

- **Hosted**: for shared hosting. It is the cheapest way to start, and you don't manage a machine. See the [Hosting Guide](AvaProxy-Server-Hosting-Guide).
- **Dedicated**: for a VPS, a cloud machine or a computer at home, where you can open ports. See the [VPS Guide](AvaProxy-Server-VPS-Guide).

### What does my hosting need?

For the Hosted server, a plan that supports ASP.NET Core. The portable package needs the .NET 10 runtime, and it is the one to use on IIS. The Windows and Linux packages include the runtime.

WebSockets are optional but recommended, because connections are faster with them.

### Do I need HTTPS or a domain name?

HTTPS is not required. AvaProxy encrypts the traffic itself, also over plain HTTP. HTTPS adds another layer and makes the connection look like a normal website, so turn it on if your hosting offers it.

A domain name is not required for the Dedicated server, a public IP address is enough.

### Which transport type should I choose?

You don't need to choose. All of them are enabled by default, and we recommend keeping it that way. The app tries them in order and uses the first one that works.

Change them only if you are sure what you are doing. See [Transport Types Explained](AvaProxy-Transport-Types-Explained).

### How many people can use my server?

It mostly depends on your hosting. Create one access key for each device. The "full load" numbers in the settings only control the load indicator that users see. They don't block anyone.

### Can I limit what a user can do?

Yes. For each key you can set a download speed, an upload speed, a total amount of data and an end date. To use the same speed and data limits for many keys, create a policy profile.

### How do I stop someone from using my server?

Delete their key in the Admin UI. This doesn't affect other keys.

### Which changes make me share the keys again?

The shared keys contain the address and settings of your server. Share them again after you:

- change the public host or the hosting path
- change the ports or the order of the transport types
- change the Root Domain Name
- rotate the Server Public Key

After the last two, none of the keys you shared before will work.

### How do I update the server without losing my keys?

Keep the `App_Data` folder. It holds the keys and settings of your server, and the keys you already shared depend on it. Make a copy of it first, then replace the other files with the new version.

Keep the copy in a safe place, because it contains the private key of your server.

### Can users reach my server's private network?

No. The server refuses connections to private addresses and to the server machine itself.
