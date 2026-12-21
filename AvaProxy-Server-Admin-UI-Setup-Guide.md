This guide walks you through the first-time setup of an AvaProxy Server in the Admin UI, and the main pages you use after that. It works for both server types: **AvaProxy Server for Hostings** and the **AvaProxy Dedicated Server** for VPS.

If you haven't installed the server yet, start with one of these guides:

- [AvaProxy Server for Hostings](https://github.com/avashield/AvaProxy/wiki/AvaProxy-Server-Hosting-Guide)
- [AvaProxy Server for VPS](https://github.com/avashield/AvaProxy/wiki/AvaProxy-Server-VPS-Guide)

---

## Open the Admin UI

- **Hosting:** open your website's address in a browser, for example `https://ava.yourdomain.com`.
- **VPS:** open `http://localhost:29000/` in a browser on the server machine. By default, the Admin UI can only be opened from the server itself.

The first time you open it, you see the **Welcome to Setup** page.

> **Important:** Finish the setup right away. Until setup is finished, anyone who opens this page can run it and create the admin account.

---

## Step 1: Requirement checks

Click **Start Checking**. The setup checks three things:

| Check | What it means |
|---|---|
| Websocket Requirements | WebSockets work on your server. The Admin UI needs them to work properly. |
| Secure Http Access | The server can be reached over HTTPS. |
| Plain Http Access | The server can be reached over plain HTTP. |

When the checks are done, click **Continue**.

If a check fails:

- **WebSocket failed:** the button changes to **Continue with warning**. You can go on, but the Admin UI will not work properly. On hosting, turn on WebSockets in your control panel or ask your hosting provider, then open the page again.
- **Secure Http or Plain Http not accessible:** clients can't use that one. On hosting, plain HTTP usually fails because the host forces HTTPS. Turn off the "HTTPS only" option in your control panel if you want plain HTTP too. AvaProxy encrypts the data even over plain HTTP.

---

## Step 2: Create the admin account

Enter a **Login Name** and a **Password**, repeat the password, and click **Create Account**.

Keep these somewhere safe. You need them every time you open the Admin UI.

---

## Step 3: Server configuration

| Setting | What to enter |
|---|---|
| Public Host | The domain name or IP address that clients connect to, without `http://` or a port. It is filled in with the detected address. Check that it is the public one, because it goes into every access key you share. |
| Hosting Path | Hosting only. The path the server is reached at. It is filled in for you, and you can keep it. |
| Display Name | The server name that users see in the client app. Up to 15 characters. |
| Root Domain Name | VPS only. Used to create the server's own certificate. Click **Random** to fill it in. If you change it later, all existing access keys stop working and must be shared again. |

Below these, the page shows what the shared link will look like, for example `ava://ava.yourdomain.com/...`.

**Server Capacity Parameters**

**Full Load Max Users Count**, **Full Load Max Connections** and **Full Load Max RAM** set what "full load" means for your server. Clients use them to show how busy the server is. They don't limit anything. The page suggests values based on your hardware, and you can keep them.

**Server Transport Ports**

Here you turn transport types on or off, set their ports, and set their order. Clients try them from top to bottom and use the first one they can reach. At least one must be on. If you're not sure, keep the defaults. To learn more, see [AvaProxy Transport Types Explained](https://github.com/avashield/AvaProxy/wiki/AvaProxy-Transport-Types-Explained).

Click **Update Config**.

---

## Step 4: Initial access keys

The setup creates your first access keys. Each one shows its name, when it expires, and the access secret.

Click **Share Secret** to copy or share a key. Send it to the person who will use it. They add it in the AvaProxy app with **Add Server**.

You can add more keys and change these later. Click **Finish**.

---

## Step 5: Done

The last page shows your server name, the **Admin Panel Link** and the **Client Access Uri**. Bookmark the Admin Panel Link.

Click **Open Admin Panel** and sign in with the account you created.

---

## After Setup

The Admin UI has these pages:

**Access Keys**

All your keys, with their policy profile, expiry date and status. You can add a key, change it, or share it again with **Share Secret**.

When you add or change a key, you choose its policy profile and when it expires: **Never**, after a set duration, or on a specific date.

One access key works on one device at a time. If someone moves the key to another device, it works there after about one hour.

**Policy Profiles**

A policy profile sets the download speed, upload speed and total data cap (upload and download together) for the keys that use it. Leave a value empty for unlimited. Every key uses one profile.

**Settings**

The same server settings as in the setup, plus a few more:

- **Server Config:** Public Host, Hosting Path (hosting only), Display Name and the server public key. On VPS, also the Admin UI port, **Allow Remote Access** and Root Domain Name.
- **Transport Ports:** transport types, their ports and their order.
- **Capacity:** the full load values from the setup.
- **Encryption** and **DNS:** encryption and DNS filter settings.

Click **Save Changes** to apply your changes. Some changes need a restart. Then a **Restart Server** button appears.

> **Allow Remote Access** (VPS only) lets you open the Admin UI from other machines. It has security risks, so turn it on only if the port is protected.

---

## When you need to share keys again

The access keys you shared contain your server's address and settings. Share them again after you change any of these:

- Public Host
- Hosting Path
- Transport ports, or the order of transport types

Changing the **Root Domain Name** or rotating the **server public key** makes all existing keys stop working. Users need new keys after that.

---

*Need help? Join the [Discussions](https://github.com/avashield/AvaProxy/discussions) to ask questions or share tips with the community.*