Here some notes about provisioning the VMware Skyline Collector Appliance.

# VMware Skyline Collector 2.7
[Weblink](https://my.vmware.com/group/vmware/downloads/details?downloadGroup=SKYLINE-270&productId=1120)

The appliance runs on Photon OS 2.0.
1) Change password
   On Photon OS splash screen press e
   after line ending with cmdline add "rw init /bin/bash"
   Press F10
   umount /
   reboot
   on prompt type passwd. Change password.
2) Start /opt/vmware/share/vami/vami_config_net
3) set ntp
4) Register on https://console.cloud.vmware.com/
   "Skyline requires an active Production, Premier or Success 360 entitlement for the installation to proceed. We do not have a trial version of Skyline." [Weblink](https://communities.vmware.com/t5/Skyline-Community-Discussions/Test-token-for-VMware-Skyline-Collector/m-p/2838595#M2821)