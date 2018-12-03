### Move existing docker VM

* Open Hyper-V manager. The VM for docker is called MobyLinuxVM.
* Right-click MobyLinuxVM
* Select Move
* Select desired location

### Set location of futures Hyper-V VMs

In a powershell terminal (destination folders must exist)

`SET-VMHOST –computername <computer> –virtualharddiskpath 'D:\Hyper-V\Virtual Hard Disks' `

`SET-VMHOST –computername <computer> –virtualmachinepath 'D:\Hyper-V\VMs'`

Source: https://stackoverflow.com/questions/40465979/change-docker-native-images-location-on-windows-10-pro