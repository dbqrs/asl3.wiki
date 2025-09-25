> \[!IMPORTANT]
> If you didn’t set a static IP during install of Debian, I highly recommend you do that **before** running the installer.
> See [this guide](https://github.com/dbqrs/asl3/wiki/03-%E2%80%90-Configure-a-Static-IP-Address) for an easy how to.

> \[!CAUTION]
> Review the installer script before running it: [https://asl.dbqrs.com](https://asl.dbqrs.com)

> \[!NOTE]
> This script installs AllStarlink 3, Allmon 3, Cockpit, Sudo, and required dependencies. It automates the creation of a self-signed SSL certificate to enable HTTPS, valid for 10 years. It adds necessary system paths and creates a logfile located at /var/log/asl3_setup.log

---

## Run Installation Script

> \[!IMPORTANT]
> You **must** be logged in as the **root** user. At the command line type: **su -**  then enter the root passowrd you created when you installed Debian.

### 1) Install `curl`

```bash
apt update
apt install -y curl
```

### 2) Run the installer

curl -sSL https://asl.dbqrs.com | bash

### 3) After Installation Download SSL Certificate

```bash
============================================================
 Done.
  - HTTPS URL(s):
    https://192.168.51.111/  **<<-- Link to the AllStarLink 3 Homepage**
    
    https://asl3/ **<<-- Ignore this**
  - Install this CA on client devices: http://192.168.51.111/host-local-ca.crt **<<--SSL Certficate for Chrome, Firefox, Edge, etc..**
  - Cert SANs: IP:192.168.51.111,DNS:asl3
  - IP assignment detected: static
****============================================================
```

