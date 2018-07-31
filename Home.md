Welcome to the mac-dev wiki!

```bash

# VNC

sudo /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart \
        -activate \
        -configure -access -on \
        -clientopts -setvnclegacy -vnclegacy yes \
        -clientopts -setvncpw -vncpw ${new_vnc_password} \
        -restart -agent \
        -privs -all

```

# Verbose Mode

```bash
sudo nvram boot-args="-v" # verbose mode on
sudo nvram boot-args="" # verbose mode off
```

Reference:

 - http://www.idownloadblog.com/2015/08/17/how-to-boot-your-mac-in-verbose-mode/
