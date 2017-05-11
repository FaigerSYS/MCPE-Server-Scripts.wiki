## Downloading start script
It is automatically downloaded when the kernel is installed by our installer. If you want to install it separately, follow this instruction
 - **Using wget**

`wget --no-check-certificate -O start.sh https://raw.githubusercontent.com/FaigerSYS/MCPE-Server-Scripts/master/start.sh && chmod +x start.sh`
 - **Using curl**

`curl --insecure -o start.sh https://raw.githubusercontent.com/FaigerSYS/MCPE-Server-Scripts/master/start.sh && chmod +x start.sh`

***
## Start script usage
Usage: **./start.sh [options]**

Option|Description
------|-----------
-r, -l|Enable auto-restart
-w [sec]|Set wait pause for auto-restart
-o|Disable auto-restart
-c|Clean port
-p [path]|Set path to PHP binary
-k, -f [path]|Set path to kernel
-i|Set path to root folder of the server
-g|First look for binary and kernel in the folder in which you are now
