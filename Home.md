Welcome to the mac-dev wiki!

# VNC


sudo  /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -activate -configure -access -on -clientopts -setvnclegacy -vnclegacy yes -clientopts -setvncpw -vncpw vnc -restart -agent -privs -all

sudo  /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -access -on -configure -allowAccessFor -allUsers -configure -restart -agent -privs -all
