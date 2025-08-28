<p align="center">
  <img
    src="https://github.com/dbqrs/asl3/blob/321d97e0f748f873e92b4c3607e819e3bf3eb061/logo.png"
    alt="Unofficial ASL3/Debian Logo"
    title="ASL3 / Debian"
    width="210"
    height="200"
  />
</p>

> \[!IMPORTANT]
> If you didn’t set a static IP during install of Debian, I highly recommend you do that **before** running the installer.
> See [this guide](#configure-a-static-ip-address-in-debian-12-linux) for an easy how to.

> \[!WARNING]
> Review the installer script before running it: [https://asl.dbqrs.com](https://asl.dbqrs.com)

> \[!NOTE]
> This script installs AllStarlink 3, Allmon 3, Cockpit, Sudo, and required dependencies. It automates the creation of a self-signed SSL certificate to enable HTTPS, valid for 10 years. It adds necessary system paths and creates a logfile located at /var/log/asl3_setup.log

## Download Links
[debian-12.11.0-amd64-netinst.iso](https://cdimage.debian.org/cdimage/archive/12.11.0/amd64/iso-cd/debian-12.11.0-amd64-netinst.iso) - Debain 13 was released on 2025/08/09, but is not yet compatible with the current AllStarLink packages. Debian 12 users can expect security updates and support until 2028/06/30.

[Rufus bootable USB creator](https://rufus.ie/en/)

---

## Install Debian 12 for AllStarLink
[Install Debian 12 for AllStarLink](https://www.youtube.com/watch?v=OND_Ea3YM8o) - This video will walk you through the installation of Debian. 

---
## Install AllStarLink 3

> \[!IMPORTANT]
> You **must** be logged in as the **root** user. At the command line type: **su -**  then enter the root passowrd you created when you installed Debian.

### 1) Install `curl`

```bash
apt update
apt install -y curl
```

### 2) Run the installer

```bash
curl -sSL https://asl.dbqrs.com | bash
```

---

## Setting up AllStarLink 3 on Shari PI

For a great tutorial on setting up AllStarLink 3 with your Shari PI, watch this video from [GraymanPOTA](https://graymanpota.com/):

[![Setting up AllStarLink 3 on Shari PI](https://img.youtube.com/vi/NPgTRa5bpnY/0.jpg)](https://www.youtube.com/watch?v=NPgTRa5bpnY)

---



