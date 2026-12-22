# Privacy Policy for AvaProxy Apps

AvaProxy is committed to ensuring your security, privacy, and digital freedom. This Privacy Policy outlines how we handle data in both **AvaProxy Client** and **AvaProxy Server** applications.

Jump to:
- [AvaProxy Client](#avaproxy-client-for-android-windows-ios-mac)
- [AvaProxy Server](#avaproxy-server)

---

## AvaProxy Client (for Android, Windows, iOS, Mac)

### Security & Online Activity

- AvaProxy is designed with **security and privacy** as a core principle.
- **We do not track, store, or log your online activity** or browsing data.
- No user-identifiable internet traffic is recorded or retained.

### Anonymous Analytics

We collect **limited anonymous analytics data** to help improve the apps. This includes:

- Technical usage patterns  
- Error reports and crash logs  
- App performance metrics  

This information is collected through **Google Firebase** and **Sentry**.

> You can opt out of analytics collection in the app settings.

#### What Data Is Collected (High-Level Summary)

- **Crash reports and error logs**  
- **Technical environment details** (OS name/version, .NET runtime, SDK version)  
- **Device info** (device type, model, manufacturer, CPU architecture, charging status)  
- **App session data** (start time, release version, uptime)  
- **Memory and performance metrics** (heap size, GC pauses, thread pool usage)  
- **Interaction breadcrumbs** (e.g., name of screens which were loaded)  
- **Anonymous user/session ID** (randomly generated)  
- **Approximate geolocation** (country/region based on IP)

We never collect personally identifiable information (PII), and the data is never used for advertising, profiling, or third-party marketing.

### How We Use This Anonymous Information

All analytics data is used strictly to:

- Improve stability and reliability  
- Diagnose bugs and technical issues  
- Understand general usage trends  
- Guide future development priorities  

We never use this data for advertising, profiling, or commercial tracking.

### Android Permissions

The `QUERY_ALL_PACKAGES` permission allows the user to select which apps allow/disallow the use of the VPN.  
This is used purely for technical operation and is **never** used to scan or profile user-installed apps.

### Family-Friendly Filtering

AvaProxy is designed to be safe for families and children by default:

- **DNS-level filtering** of adult content is enforced using trusted family-safe DNS services. The current providers are listed below and may change over time:
  - Cloudflare for Families
  - CleanBrowsing Adult Filter
  - OpenDNS FamilyShield
  - AdGuard Family
  - Control D Family
  - DNS4EU Child Protection
- This blocks domains known for adult or unsafe content.  
- **No deep content inspection** or traffic analysis is performed.  
- This protection is **always enabled** and **cannot be turned off**.

### Servers & Decentralization

AvaProxy is a **self-hosted and decentralized solution**:

- Users can add their own server or receive one from a trusted party.  
- AvaProxy supports adding **third-party servers** via shared access keys.  
- If a server has logging **enabled**, the client will:
  - Display a **warning when adding the server**
  - Show a **different icon** in the server list
  - Present a **logging warning** in the server information screen

> **Disclaimer:** AvaProxy does not monitor or control the traffic of third-party servers. Outgoing data is **not guaranteed** and is used **at your own risk**.

---

## AvaProxy Server

### Logging & Online Activity

- **AvaProxy Server does not log or record any online activity by default.**  
- Server administrators can **manually enable or disable logging**.  
- If logging is enabled:
  - Users connecting to the server will be **clearly notified**
  - A **warning icon** appears on the client
  - The server info screen will show a **logging warning box**

We encourage all server hosts to disclose logging settings to their users and respect user privacy.

### Anonymous Analytics

Similar to the client, AvaProxy Server collects **limited anonymous analytics** for stability and diagnostics, using **Google Firebase** and **Sentry**. This includes:

- Error reports  
- Crash diagnostics  
- Basic technical metrics  

#### What Data Is Collected (High-Level Summary)

- **Crash reports and error logs**  
- **Operating system and runtime version**  
- **Device type and system specs**  
- **Memory usage and runtime performance**  
- **Breadcrumbs indicating steps leading to crashes**  
- **App version and environment (debug/release)**  
- **Random session/user ID**  
- **Approximate geolocation based on IP (non-stored)**

This data is fully anonymous and used solely for improving AvaProxy’s performance and reliability.

### How This Data is Used

Analytics are used solely to:

- Improve server stability and performance  
- Debug and fix crashes  
- Guide future updates and reliability improvements

We do **not** use this data for advertising, profiling, or sharing with third parties.

### Optional UI Control

AvaProxy Server includes an optional management interface (web UI).  
This UI can be **completely disabled** by the server host if preferred.

---

## Contact

For questions, concerns, or feedback, please visit [https://avaproxy.com](https://avaproxy.com) or reach out via the support form on the website.
