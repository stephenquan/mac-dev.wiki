Welcome to the mac-dev wiki!

```bash

# VNC

vnc_password=secret
sudo /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart \
        -activate \
        -configure -access -on \
        -clientopts -setvnclegacy -vnclegacy yes \
        -clientopts -setvncpw -vncpw ${vnc_password} \
        -restart -agent \
        -privs -all
```

# Verbose Mode

```bash
sudo nvram boot-args="-v" # verbose mode on
sudo nvram boot-args="" # verbose mode off
```

# Clicking the Allow button over Screen Sharing:

 - Shift Command 4
 - Hover over the Allow button
 - Note the x, y coordinates (e.g. 620, 534)
 - osascript -e 'tell application "System Events" to click at {620, 534}'
 - osascript -e 'tell application "System Events" to keystroke "4" using {shift down, command down}'

Reference:

 - http://www.idownloadblog.com/2015/08/17/how-to-boot-your-mac-in-verbose-mode/
