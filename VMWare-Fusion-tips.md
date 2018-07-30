# Starting a guest VM from command line


```bash
export PATH=${PATH}:'/Applications/VMware Fusion.app/Contents/Library'
vmrun start "${path_to_vmx_file}"
```

# Booting a guest VM into Recovery without using Command+R

1. Shutdown the guest VM
2. Edit the .vmx configuration file and add the following

> macosguest.forceRecoveryModeInstall = "TRUE"

3. Start the VM

# Booting a guest VM into normal mode

1. Shutdown the guest VM
2. Edit the .vmx configuration file and remove

> macosguest.forceRecoveryModeInstall = "TRUE"

3. You may also need to remove the nvram files
4. Booth the guest VM

# References

 - https://derflounder.wordpress.com/2017/08/01/setting-a-macos-vm-to-automatically-boot-to-recovery-hd-using-vmware-fusion/
