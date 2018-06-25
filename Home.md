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