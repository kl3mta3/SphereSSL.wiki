<p align="center">
  <img src="https://github.com/kl3mta3/SphereSSL/blob/master/Images/SphereSSL_ICON.png" alt="SphereSSL Logo" width="300"/>
</p>

**<p align="center">
<b>One cert manager to rule them all, one CA to find them, one browser to bring them all, and in encryption bind them.</b>
</p>**



**SphereSSL** is a modern, user-friendly certificate manager for Windows, built with ASP.NET. Designed to make SSL certificate creation and renewal effortless, SphereSSL handles both manual and automated DNS challenges, supports multiple DNS providers, and puts the power of SSL in the hands of everyone—from individuals to organizations. There will never be limits on the amounts of certs you can manage or create.  

---

## Features

- **Fast, Intuitive Dashboard:** Simple “Quick Create” flow, certificate management, and helpful links.
- **Auto & Manual DNS:** Supports automated record creation with Cloudflare, and manual entry for other providers.
- **Renewal Scheduling:** Easily set up renewals, toggle auto-renew, and receive notifications.
- **Multi-User Support:** Orders can be assigned to users for collaborative management (future roadmap).
- **Logging & Transparency:** Real-time logs, status updates, and clear error reporting with SignalR.
- **Runs Anywhere:** Desktop, web, or as a Windows Service. Coming soon: Enterprise SaaS!
- **No Cost:** Unlimited free certificates and renewals. Donations welcome.

---

## Screenshots

### Dashboard – Quick Create & Certificates

![Dashboard Screenshot](https://github.com/kl3mta3/SphereSSL/blob/master/Images/ssl1.png)

---

### Add DNS Challenge

![Add DNS Challenge](https://github.com/kl3mta3/SphereSSL/blob/master/Images/ssl2.png)

---

### Verify DNS Challenge & Download Certificate

![Verify Challenge](https://github.com/kl3mta3/SphereSSL/blob/master/Images/ssl3.png)

---

### Certificate Details

![Certificate Details](https://github.com/kl3mta3/SphereSSL/blob/master/Images/ssl4.png)

---

## How It Works

1. **Enter your Email & Domain:**  
   Provide a valid email (for recovery & notifications) and your domain name.

2. **Choose Save Location & Provider:**  
   Select where to save certificates and pick your DNS provider. If supported, SphereSSL will automate the DNS challenge for you.

3. **Challenge & Verification:**  
   - **Automatic:** SphereSSL creates the necessary DNS record via API.
   - **Manual:** You’ll be guided step-by-step to add a DNS TXT record.

4. **Renewal & Notifications:**  
   Set up auto-renewal or renew manually anytime. Optionally, receive notifications via the tray app or email (more options coming).

5. **Download & Manage:**  
   Download certificates instantly or let SphereSSL manage them for you.

---

## Security & Privacy

- All keys and certificates are stored **locally** unless you choose to sync/backup (future feature).
- Your information is never shared or uploaded—what happens on your machine, stays on your machine.
- Supports industry best practices (Let’s Encrypt, ACME protocol).

---

## Installation

### 1. **Download & Extract**
Grab the latest release from the [Releases](https://github.com/kl3mta3/SphereSSL/releases) page and extract to your preferred directory.

### 2. **Run**
- **Desktop/Web:**  
  Double-click SphereSSL.exe.  
  Visit `http://localhost:7171/Dashboard` in your browser.
- **Windows Service (Advanced):**  
  Allows 24/7 background operation.

### 3. **Configure**
- Open the dashboard, enter your details, and follow the prompts!
- No complex setup. Everything is designed to “just work”.

---


## Roadmap

- **Multi-user dashboard** with order/user assignment & permissions.
- **Multi Domain Requests and wildcards.
- **Enterprise SaaS edition** – paid tier for companies, with team management and advanced integrations.
- **More DNS provider APIs** (route53, GoDaddy, etc).
- **Notifications via webhook, email, and push.**
- **Installer/Uninstaller, auto-updates,** and more.
- **Windows Service mode:** background renewals with tray app control.
- **Documentation & video guides.**

---

## Contributing

Pull requests, feature suggestions, and issue reports are welcome!  
If SphereSSL helps you, consider starring the repo.

---

## License

**SphereSSL** is open source, licensed under the **Business Source License 1.1 (BSL 1.1)**

**Licensor:** Kenneth Lasyone (“Kenny”) / Sphere / SphereNetwork  
**Change Date:** None (license will not automatically convert to a more permissive license).

---

**Permission is hereby granted** to any individual or entity (“You”) to use, copy, modify, and self-host this software for **non-commercial purposes only**.

### You MAY NOT:
- Copy, distribute, or sublicense this software, in whole or in part, for any commercial purpose.
- Use this software, or any portion thereof, in any paid or revenue-generating service, SaaS, or product.
- Rebrand, resell, or otherwise profit from this software **without prior written consent from the Licensor**.

For any commercial use, or to obtain written permission, **contact:**  
`Kl3mta3@gmail.com`

Violation of these terms may result in revocation of this license and potential legal action.  
Sorry, not sorry! Don’t make me come over there.

---

> THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND.

[See the full Business Source License 1.1](https://mariadb.com/bsl11) for more details.
---

*SphereSSL—SSL for humans, not just wizards.*