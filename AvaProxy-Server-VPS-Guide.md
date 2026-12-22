The **AvaProxy Dedicated Server** is designed for environments where you have full control over the OS and networking — VPS, cloud VMs, home servers, or any machine where you can open ports and manage processes.

This version supports **Direct TCP** and **Direct HTTPS** transport types, giving clients a fast, direct connection without routing through a hosting provider.

See also: [AvaProxy Transport Types Explained](./AvaProxy-Transport-Types-Explained)

---

## Requirements

- **Framework-Dependent (portable package):** ASP.NET Core Runtime 10.0 or newer ([Download .NET](https://dotnet.microsoft.com/download))
- **Self-Contained:** No runtime required (bundled executable)
- A machine with a public IP address or a domain pointing to it
- Ability to open inbound firewall ports
- Administrator / root access

---

## Default Ports

| Purpose | Port | Protocol | Accessible From |
|---|---|---|---|
| Direct TCP transport | 11000 | TCP | Public (must be opened in firewall) |
| Direct HTTPS transport | 443 | TCP | Public (must be opened in firewall) |
| Admin UI | 29000 | HTTP | Localhost only (default) |

> **Note:** Port 443 requires administrator/root privileges or binding capabilities to run. If you cannot use 443, you can change the Direct HTTPS port in the Admin UI after first run.

---

## Download

Get the latest Dedicated Server build from the Releases page:

[https://github.com/avashield/avaproxy/releases/latest](https://github.com/avashield/avaproxy/releases/latest)

Download the **Dedicated** package for your system and extract it to a directory of your choice (e.g. `C:\AvaServer` on Windows or `/www/wwwroot/avaproxy-dedicated` on Linux).

- `AvaProxy-ServerDedicated-win-x64.zip`: Windows (self-contained)
- `AvaProxy-ServerDedicated-linux-x64.zip`: Linux on Intel or AMD (self-contained)
- `AvaProxy-ServerDedicated-linux-arm64.zip`: Linux on ARM (self-contained)

---

## Running the Server

Run the server from its own folder. It keeps its settings and data in an `App_Data` folder inside the folder you start it from.

**Windows**

```cmd
AvaServer.exe

```

**Linux (Self-Contained)**

Make sure the executable permission is set before running:

```bash
chmod +x /www/wwwroot/avaproxy-dedicated/AvaServer
cd /www/wwwroot/avaproxy-dedicated
./AvaServer

```

**Linux (Framework-Dependent)**

```bash
cd /www/wwwroot/avaproxy-dedicated
dotnet AvaServer.dll

```

On first run, the server starts and the Admin UI becomes available at:

```
http://localhost:29000/

```

Open this in a browser on the same machine to complete the initial setup wizard.

> By default, the Admin UI only listens on localhost and can't be reached from outside the machine. You can change this with **Allow Remote Access** in the server settings of the Admin UI. The Admin UI warns that this has security risks.

---

## First-time Setup

1. Open `http://localhost:29000/` in a browser on the server machine. It opens the setup page.
2. Click **Start Checking** to run the requirement checks, then **Continue**
3. Create an admin account
4. Check the **Public Host** (the public IP address or domain that clients connect to), then set the **Display Name** and **Root Domain Name**. Check the capacity values and transport ports, then click **Update Config**
5. Copy or share the initial access keys, then click **Finish**

You can change the transport ports later in the server settings of the Admin UI.

---

## Firewall Configuration

After setup, open the ports that your enabled transport types use. Adjust port numbers if you changed them from defaults in the Admin UI.

### Windows — Windows Defender Firewall

```cmd
netsh advfirewall firewall add rule name="AvaProxy DirectTCP" dir=in action=allow protocol=TCP localport=11000
netsh advfirewall firewall add rule name="AvaProxy DirectHTTPS" dir=in action=allow protocol=TCP localport=443

```

Alternatively, open **Windows Defender Firewall with Advanced Security** and create a new Inbound Rule for each port (Type: Port, Protocol: TCP).

### Linux — ufw

```bash
sudo ufw allow 11000/tcp
sudo ufw allow 443/tcp
sudo ufw reload

```

### Linux — firewalld

```bash
sudo firewall-cmd --permanent --add-port=11000/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

```

---

## Keeping the Server Running

### Windows — Windows Service (recommended)

Register AvaProxy as a Windows Service so it starts automatically with the machine and restarts on failure. You need a small free tool for this. Choose one of these two:

- **Servy** is a desktop app that runs any program as a Windows Service. Choose it if you prefer to fill in a window and click buttons.
- **WinSW** is a single file that does the same with a small config file and a few commands. Choose it if you prefer the command line, or set up more than one server.

#### Option A: Servy

1. Download the installer from the [Servy releases page](https://github.com/aelassas/servy/releases/latest) and install it. You can also run `winget install servy`.
2. Open Servy and fill in the **Main** tab:
   * **Service Name:** `AvaProxyServer`
   * **Process Path:** `C:\AvaServer\AvaServer.exe`
   * **Startup Directory:** `C:\AvaServer`
   * **Startup Type:** Automatic
3. In the **Recovery** tab, turn on **Enable Health Monitoring** and set **Recovery Action** to **Restart Service**.
4. Click **Install**, then **Start**.

To remove the service later, click **Stop** and then **Uninstall** in Servy.

#### Option B: WinSW

1. Download `WinSW-x64.exe` from the [WinSW releases page](https://github.com/winsw/winsw/releases/latest).
2. Copy it to `C:\AvaServer` and rename it to `AvaProxyServer.exe`.
3. In the same folder, create a file named `AvaProxyServer.xml`:

```xml
<service>
  <id>AvaProxyServer</id>
  <name>AvaProxy Dedicated Server</name>
  <description>AvaProxy Dedicated Server</description>
  <executable>C:\AvaServer\AvaServer.exe</executable>
  <workingdirectory>C:\AvaServer</workingdirectory>
  <onfailure action="restart" delay="5 sec"/>
</service>
```

4. Open an elevated Command Prompt and run:

```cmd
cd /d C:\AvaServer
AvaProxyServer.exe install
AvaProxyServer.exe start
```

To remove the service later:

```cmd
cd /d C:\AvaServer
AvaProxyServer.exe stop
AvaProxyServer.exe uninstall
```

---

### Linux — systemd (recommended)

#### 1. File Permissions & Capabilities

Ensure the executable bit is set, and give the binary permission to bind to low ports (like `443` or `80`) without requiring full root privileges:

**Self-Contained Executable:**

```bash
sudo chmod +x /www/wwwroot/avaproxy-dedicated/AvaServer
sudo setcap 'cap_net_bind_service=+ep' /www/wwwroot/avaproxy-dedicated/AvaServer

```

**Framework-Dependent (.dll):**

```bash
sudo setcap 'cap_net_bind_service=+ep' /usr/bin/dotnet

```

#### 2. Create the Service Unit File

Create a new service configuration:

```bash
sudo nano /etc/systemd/system/avaproxy.service

```

**Option A: Self-Contained Deployment (Default)**

```ini
[Unit]
Description=AvaProxy Dedicated Server
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/www/wwwroot/avaproxy-dedicated
ExecStart=/www/wwwroot/avaproxy-dedicated/AvaServer
Restart=always
RestartSec=5
KillSignal=SIGINT
SyslogIdentifier=avaproxy

[Install]
WantedBy=multi-user.target

```

> **Note:** If you want to run under an existing non-root user (e.g., `www-data` or your own username), change `User=root` to `User=yourusername` and ensure that user owns the app folder (`sudo chown -R yourusername /www/wwwroot/avaproxy-dedicated`).

**Option B: Framework-Dependent (`dotnet AvaServer.dll`)**

```ini
[Unit]
Description=AvaProxy Dedicated Server
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/www/wwwroot/avaproxy-dedicated
ExecStart=/usr/bin/dotnet /www/wwwroot/avaproxy-dedicated/AvaServer.dll
Restart=always
RestartSec=5
KillSignal=SIGINT
SyslogIdentifier=avaproxy

[Install]
WantedBy=multi-user.target

```

#### 3. Enable and Start

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now avaproxy

```

Check status:

```bash
sudo systemctl status avaproxy

```

View live logs:

```bash
sudo journalctl -u avaproxy -f

```

---

## After Installation

Once the server is running and ports are open:

* Open the Admin UI at `http://localhost:29000/` to manage access keys and settings
* Share access keys with your clients
* Clients connect using the **AvaProxy Client** app

---

*Need help? Join the [Discussions](https://github.com/avashield/AvaProxy/discussions) to ask questions or share tips with the community.*