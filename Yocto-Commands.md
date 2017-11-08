### Commands

To build kernel. Based on kernel we are using:  
`
bitbake linux-yocto  
or  
bitbake linux-imx  
or  
bitbake linux-intel  
`  
To compile specific bb file:  
`  
bitbake -b <bb file full path>  
`  
To clean local state but keep downloaded image  
`  
bitbake -c cleansstate linux-yocto  
`  
To clean everything, next compilation will again download the source code  
`  
bitbake -c cleanall linux-yocto  
`  
To clean temp  
`  
bitbake -c clean <pkg>  
`  
To clean temp and sstate-cache  
`  
bitbake -c cleansstate <pkg>  
`  
To remote temp, sstate-cache and fetch/downloads  
`  
bitbake -c cleanall <pkg>  
`  

Selectavely compiled modules doesn't get into rootfs. To add it in rootfs, 1st clean state and then rebuild the target. It will re-generate the rootfs and so image.  
`  
bitbake -c cleansstate <target name>  
bitbake <target name>  
`  
To run kernel menuconfig.  
`  
bitbake -c menuconfig linux-yocto  
`  
### Change kernel layer
To change kernel layer in existing repo, such as in poky,
download available layer file from https://github.com/openembedded/openembedded-core.git  
Alternativelly, custom kernel could also be added as explained in next section.
### Add new kernel layer
You should have or create kernel bb layer for having kernel source.  
Once you have kernel source, add following in your local.conf file.  

`PREFERRED_PROVIDER_virtual/kernel ?= "<bb_layer_name>"`  
`PREFERRED_VERSION_<bb_layer_name> ?= "<version>"`  
  
E.g.  
  
`mkdir -p meta-imx/recipes-kernel/linux/linux-imx_4.11.bb`  
or better way to generate all necessary file using poky script  
`scripts/yocto-layer create <new layer name>`
Add whatever you want in bb file.  
  
`vi build/local.conf`  
  
`PREFERRED_PROVIDER_virtual/kernel ?= "linux-imx"  `
`PREFERRED_VERSION_linux-imx ?= "4.11%" ` 
  
Once you are good with it you can merge build/local.conf to your target such as local.conf.sample or what ever name you have given.  

### Devshell
  
To run specific commands such as do_compile, for a target in openembedded environment, devshell could be used.  
`  
bitbake -c devshell <target>  
`  
This opens up devshell terminal in new window by going into target location. And on that we we can execute commands for development/debugging.  
  
`  
bitbake -c devshell linux-yocto  
`  
In new devshell we can give commands as working on it locally, e.g.:  
`  
make menuconfig  
make  
`  
https://www.openembedded.org/wiki/Devshell  
  
### To create customized config for kernel
`  
bitbake linux-yocto -c menuconfig  
`  
Do the needed changes and save. And create diffconfig, which will be a .cfg file. Let's say, gpio.cfg  
`  
bitbake linux-yocto -c diffconfig  
`  
  
Create customized layer  
`  
mkdir -p custom-layer/recipes-kernel/linux/linux-yocto/files  
cp <>/gpio.cfg custom-layer/recipes-kernel/linux/linux-yocto/files/  
touch custom-layer/recipes-kernel/linux/linux-yocto/linux-yocto_%.bbappend  
echo >> FILESEXTRAPATHS_prepend := "${THISDIR}/files:"  
echo >> SRC_URI += "file://gpio.cfg"  
`  
Now, bitbaking linux-yocto will include these changes, once custom-layer is added in local/bblayer.conf file.  
  
There had been issues where compilation doesn't work for 32 bit, x86, system. With the error,  
  
### wic tool  
We have created images for the target, bootloader, kernel, initramfs, rootfs, etc, not necessarily all but depends on target. Now we need to flash all these into a bootable medium, mmc, usb, etc. Ether we can flash or copy all seperately into the bootable medium or we can use `wic` tool provided by openembedded. Wic takes the target imaged built and create ready to `dd` image. wic has several options as well to customize file system, such as where to place bootloader into file system, where to place kernel, etc. Below is the simple command to create `dd`able image. For any customization, check wic help.  
  
`  
wic <taget image name> -e <bitbaked target name>  
`  
  
### References
https://community.nxp.com/docs/DOC-100847  