https://elinux.org/R-Car/Boards/Yocto-Gen3/v3.21.0
https://developers.redhat.com/blog/2018/10/22/introduction-to-linux-interfaces-for-virtual-networking/

***

local.conf
#if not assigned assign value
MACHINE ?=
#openssl forcing
PREFERRED_VERSION_openssl_forcevariable  = "1.1.1%"
PREFERRED_VERSION_openssl-native  = "1.1.1%"
PREFERRED_VERSION_nativesdk-openssl = "1.1.1%"
PREFERRED_VERSION_openssl  = "1.1.1%"
# control the threads
BB_NUMBER_THREADS = "2"
#sytemd forcing
DISTRO_FEATURES_append = " systemd"
DISTRO_FEATURES_BACKFILL_CONSIDERED += "sysvinit"
VIRTUAL-RUNTIME_init_manager = "systemd"
VIRTUAL-RUNTIME_initscripts = "systemd-compat-units"

***
bbfile
======
#add for certain machine
IMAGE_INSTALL_append_rcar = " "

add certain image
IMAGE_INSTALL_append += " "

#remove certain image
IMAGE_INSTALL_remove += " "

postprocess (){
  find ${IMAGE_ROOTFS} -type f -name "data.txt" -exec sed -i  's/test1/test2/g' {} +
  find ${IMAGE_ROOTFS} -type f -name "data.txt" -exec sed -i 's/\"path\".*/\"path\" : \"\/tmp\/test2\/\",/g' {} + 
}
ROOTFS_POSTPROCESS_COMMAND+= " \
         postprocess; \
        "



 
