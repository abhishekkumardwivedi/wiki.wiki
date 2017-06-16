### Create VM
This is tried in ubuntu 17.04.  
`# wget https://downloads.openwrt.org/chaos_calmer/15.05.1/x86/generic/openwrt-15.05.1-x86-generic-combined-ext4.img.gz`  
  
`# gunzip /openwrt-15.05.1-x86-generic-combined-ext4.img.gz`  
  
`# VBoxManage convertfromraw openwrt-15.05.1-x86-64-combined-ext4.img openwrt.vdi --format VDI`  

Then start VirtualBox and instead of creating disk image(vdi or so), go for selecting existing disk and select openwrt.vdi. Let the VM network in NAT to start with.  
  
### Start Network  
After OpenWrt is booted, in openwrt shell:  
`# vi /etc/config/network`  
   `config interface 'wan'`  
   `option ifname 'eth0'`  
   `option proto 'dhcp'`  

Save it and,  
`# /etc/init/network restart`  
  
Look for message: ..` eth0 NIC Link is Up` ..  
  
And network is up. If host system can ping www.google.com then openWrt should also be. Test it.  
  
### References

* https://wiki.openwrt.org/doc/uci/network