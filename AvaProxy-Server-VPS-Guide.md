The **AvaProxy Dedicated Server** is designed for environments where you have full control over the OS and networking — VPS, cloud VMs, home servers, or any machine where you can open ports and manage processes.

This version supports **Direct TCP** and **Direct HTTPS** transport types, giving clients a fast, direct connection without routing through a hosting provider.

See also: [AvaProxy Transport Types Explained](./AvaProxy-Transport-Types-Explained)

---

## Requirements

- **Framework-Dependent:** .NET 10.0 Runtime or newer ([Download .NET](https://dotnet.microsoft.com/download))
- **Self-Contained:** No runtime required (bundled executable)
- A machine with a public IP address or a domain pointing to it
- Ability to open inbound firewall ports
- Administrator / root access

---

## Default Ports

| Purpose | Port | Protocol | Accessible From |
|---|---|---|---|
| Direct TCP transport | 9000 | TCP | Public (must be opened in firewall) |
| Direct HTTPS transport | 443 | TCP | Public (must be opened in firewall) |
| Admin UI | 29000 | HTTP | Localhost only |

> **Note:** Port 443 requires administrator/root privileges or binding capabilities to run. If you cannot use 443, you can change the Direct HTTPS port in the Admin UI after first run.

---

## Download

Get the latest Dedicated Server build from the Releases page:

[https://github.com/avashield/avaproxy/releases/latest](https://github.com/avashield/avaproxy/releases/latest)

Download the **Dedicated** package and extract it to a directory of your choice (e.g. `C:\AvaServer` on Windows or `/www/wwwroot/avaproxy-dedicated` on Linux).

---

## Running the Server

**Windows**

```cmd
AvaServer.exe

```

**Linux (Self-Contained)**

Make sure the executable permission is set before running:

```bash
chmod +x /www/wwwroot/avaproxy-dedicated/AvaServer
/www/wwwroot/avaproxy-dedicated/AvaServer

```

**Linux (Framework-Dependent)**

```bash
dotnet /www/wwwroot/avaproxy-dedicated/AvaServer.dll

```

On first run, the server starts and the Admin UI becomes available at:

```
http://localhost:29000/

```

Open this in a browser on the same machine to complete the initial setup wizard.

> The Admin UI only listens on localhost and is not accessible from outside the machine.

---

## First-time Setup

1. Open `http://localhost:29000/` in a browser on the server machine
2. Create an admin account
3. Configure the server display name, Root Domain Name, and transport ports
4. Generate initial access keys to share with clients
5. Complete the wizard

---

## Firewall Configuration

After setup, open the ports that your enabled transport types use. Adjust port numbers if you changed them from defaults in the Admin UI.

### Windows — Windows Defender Firewall

```cmd
netsh advfirewall firewall add rule name="AvaProxy DirectTCP" dir=in action=allow protocol=TCP localport=9000
netsh advfirewall firewall add rule name="AvaProxy DirectHTTPS" dir=in action=allow protocol=TCP localport=443

```

Alternatively, open **Windows Defender Firewall with Advanced Security** and create a new Inbound Rule for each port (Type: Port, Protocol: TCP).

### Linux — ufw

```bash
sudo ufw allow 9000/tcp
sudo ufw allow 443/tcp
sudo ufw reload

```

### Linux — firewalld

```bash
sudo firewall-cmd --permanent --add-port=9000/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

```

---

## Keeping the Server Running

### Windows — Windows Service (recommended)

Register AvaProxy as a Windows Service so it starts automatically with the machine and restarts on failure.

Open an elevated Command Prompt or PowerShell and run:

```cmd
sc.exe create AvaProxyServer binPath= "C:\AvaServer\AvaServer.exe --windows-service" start= auto DisplayName= "AvaProxy Dedicated Server"
sc.exe description AvaProxyServer "AvaProxy Dedicated Server"
sc.exe start AvaProxyServer

```

To remove the service later:

```cmd
sc.exe stop AvaProxyServer
sc.exe delete AvaProxyServer

```

### Windows — NSSM (alternative)

[NSSM](https://nssm.cc) (Non-Sucking Service Manager) is a widely used wrapper that registers any executable as a Windows Service, with built-in restart-on-crash and log file configuration through a GUI.

1. Download NSSM from [https://nssm.cc/download](https://nssm.cc/download)
2. Open an elevated Command Prompt and run:

```cmd
nssm install AvaProxyServer

```

3. In the GUI that opens:
* **Path:** `C:\AvaServer\AvaServer.exe`
* **Startup directory:** `C:\AvaServer`


4. Click **Install service**
5. Start it with `nssm start AvaProxyServer` or from the Windows Services panel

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

```

```