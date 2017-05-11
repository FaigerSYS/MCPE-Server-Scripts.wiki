## Downloading installer
 - **Using wget**

`wget --no-check-certificate -O installer.sh https://raw.githubusercontent.com/FaigerSYS/MCPE-Server-Scripts/master/installer.sh && chmod +x installer.sh`
 - **Using curl**

`curl --insecure -o installer.sh https://raw.githubusercontent.com/FaigerSYS/MCPE-Server-Scripts/master/installer.sh && chmod +x installer.sh`

***
## Installer usage
Usage: **./installer.sh [options]**

Option|Description
------|-----------
-p [path]|Provide custom install path
-u|Update installed kernel
-k|Install only kernel
-b|Install only PHP binary
-s|Install only start script
-c|Force use 'curl' for downloading
