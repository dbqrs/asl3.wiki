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
> You **must** be logged in as the **root** user. At the command line type: **su -**  then enter the root password you created when you installed Debian.

### 1) Install `curl`

```bash
apt update
apt install -y curl
```

### 2) Run the installer

curl -sSL https://asl.dbqrs.com | bash


### 3) After Installation Download SSL Certificate

When the installation is finished you will see a message similar to this:

![Installation Finished](https://github.com/dbqrs/asl3/blob/main/finished.png)

https://192.168.51.111/ **<-- this is the AllStarLink 3 homepage**

http://192.168.51.111/host-local-ca.crt **<-- this is the download URL for the SSL Cert**

If you do not install the SSL Cert you will be presented with a security warning.  
 
![not secure](https://github.com/dbqrs/asl3/blob/main/not_secure.png)


### 4) Install SSL Cert In Browser

For best results download and install the SSL Cert into the browser of your choice. 

[Chrome](https://support.securly.com/hc/en-us/articles/206081828-Filter-How-to-manually-install-the-Securly-SSL-certificate-in-Chrome)  
[Firefox](https://docs.titanhq.com/en/3834-importing-ssl-certificate-in-mozilla-firefox.html)  

### 5) Set the password for Allmon3  

   1. Remove the default login/password.
```bash
sudo allmon3-passwd --delete allmon3
```  

   2. Set the new user login and password. You can change **allmon3** to the username of your choice or leave it as is.
```bash
sudo allmon3-passwd allmon3
```  

   3. Restart allmon3 to accept new login/password.
```bash
sudo systemctl restart allmon3 
```  

### 6) Add your user to sudo (optional)

While still logged in as root, you can add your username to sudo for convenience later. This is the username you setup when installing Debian.  

```bash
/sbin/adduser USERNAME sudo 
```
example, with username demo:  
![sudo](https://github.com/dbqrs/asl3/blob/main/sudo.png)

