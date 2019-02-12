# Installation

The latest version of the tools provided by Docker can be installed on a machine running Red Hat Enterprise by cloning the Docker repository and proceeding to install the desired components through a console. The open-source Docker tools which are kept up to date are the **Docker Engine** and **Docker Compose**.

### Install Docker Engine (RHEL 7.3 (Maipo)) (*)
1. Clone the latest Docker Engine repository

        sudo yum-config-manager --add-repo https://docs.docker.com/engine/installation/linux/repo_files/centos/docker.repo
    
1. Update Yum's repository references

        sudo yum makecache fast

1. Show versions available to be installed

        sudo yum list docker-engine --showduplicates

1. Install the Docker Engine

        sudo yum install docker-engine-1.13.1

In order to allow Docker commands to be executed without needing to use the sudo keyword, one must add their username to a created Linux group named “docker”. Once the user has been added to this group, they will have access to any command made available to the root user by the Docker daemon.

### Allow Docker without sudo (**)
Some Docker commands will always require the "sudo" keyword to be invoked; however, these steps will make a majority of the commands usable without the keyword.

1. Add a new Linux group named "docker"

        sudo groupadd docker

1. Add your {USER} to the group (Replacing {USER} with your username)

        sudo usermod -aG docker {USER}

1. Re-log to update permissions

# Docker Engine Configuration
The storage driver that one should configure Docker to use for Fedora/RedHat distributions is called **Devicemapper**. These distributions have the capacity to use other storage drivers, but, Devicemapper is the only one which is fully integrated with kernel version 3.10 (CSC Server Kernel). One should configure the Docker Engine to utilize the Devicemapper storage driver, designate a base image size of 20GBs, and enable the SELinux security protocol after installation by following these instructions:

### Docker Engine Daemon Configuration (*** & *****)
1. Create a systemd configuration directory named **"docker.service.d"**

        sudo mkdir /etc/systemd/system/docker.service.d

1. Create a configuration file in the new directory named **"docker.conf"**

        sudo touch /etc/systemd/system/docker.service.d/docker.conf

1. Edit the docker.conf file in your favorite editor, adding the following contents: 

        [Service]
        ExecStart=
        ExecStart=/usr/bin/dockerd --storage-driver=devicemapper --selinux-enabled --storage-opt dm.basesize=20G

1. Start the Docker Engine

        sudo systemctl start docker

# Devicemapper – Setup and Upkeep

Devicemapper utilizes thin provisioning and snapshots in order to manage images and containers in Docker. Initially the Devicemapper storage driver is set to a configuration mode known as “**Loop-LVM**”, which makes use of loopback mounted sparse files in order to build the thin pool used to manage the images and containers. This configuration mode has known instability issues which can cause corruption of data. One should configure Docker to run the Devicemapper storage driver in the “**Direct-LVM**” configuration mode in order to avoid running into issues if they have access to logical volumes. 
The Devicemapper storage driver has a default thin pool size of approximately 100GBs and a default maximum container size of 2GBs. The thin pool’s size must be increased to a size more than capable of maintaining the number of images a user plans to create. The thin pool must not reach its storage limit because the Docker daemon will become unresponsive if this occurs. For example, to run 3-4 1GB sized images, a thin pool size of 200GBs prevents the Docker daemon from hanging. When running the Devicemapper storage driver in Loop-LVM mode, one should increase the size of the pool by following these instructions:

### Increase Size of Loop-LVM Pool (****)

1. Check the current size of the thin pool

        sudo ls -lh /var/lib/docker/devicemapper/devicemapper/

1. Resize the thin pool ( 214748364800 Bytes )

        sudo truncate -s 214748364800 /var/lib/docker/devicemapper/devicemapper/data

1. Verify the thin pool's size has changed

        sudo ls -lh /var/lib/docker/devicemapper/devicemapper/ 

1. Reload data loop device

        sudo blockdev --getsize64 /dev/loop0
        sudo losetup -c /dev/loop0
        sudo blockdev –getsize64 /dev/loop0

1. Retrieve the {nameOfPool} (Ex. docker-8:1-123141-pool)

        sudo dmsetup status | grep pool

1. Reload the thin pool (419430400 corresponds to real total of 512 byte sectors (200 GBs))

        sudo dmsetup table {nameOfPool}
        sudo dmsetup suspend {nameOfPool} && sudo dmsetup reload {nameOfPool} --table ‘0 419430400 thin-pool 7:1 7:0 128 32768 1 skip_block_zeroing’ && sudo dmsetup resume {nameOfPool}

## Direct-LVM
Direct-LVM mode for Devicemapper makes use of block devices to create the thin pool instead of sparse files. Note that even after changing Devicemapper’s configuration mode to Direct-LVM, data kept by Docker Volumes is still stored in the the /var/lib/docker/volumes/ directory. Follow these instructions to enable Direct-LVM mode for the Devicemapper storage driver:

### Configure Direct-LVM (****)
1. `sudo systemctl docker stop`

2. `sudo yum install lvm2`

3. Create physical volume to use

        pvcreate /dev/newVolume
        vgcreate docker /dev/newVolume
        lvcreate –wipesignatures y -n thinpool docker -l 95%VG
        lvcreate –wipessignatures y -n thinpoolmeta docker -l 1%VG
        lvconvert -y –zero n -c 512K –thinpool docker/thinpool –poolmetadata docker/thinpoolmeta

9. `vi /etc/lvm/profile/docker-thinpool.profile`

       + Make the change: “thin_pool_autoextend_threshold = 80”
       + Make the change: “thin_pool_autoextend_percent = 20”

12. `lvchange –metadataprofile docker-thinpool docker/thinpool`

13. `lvs -o+seg_monitor` (Verify the lv is monitored)

14. `rm -rf /var/lib/docker/` (Back up images first!)

15. Configure daemon.json (for Docker):

        { "storage-driver": "devicemapper",
         "storage-opts": [ "dm.thinpooldev=/dev/mapper/docker-thinpool", "dm.use_deferred_removal=true", "dm.use_deferred_deletion=true"     ] }

16. `sudo systemctl start s`

Additionally, the thin pool used by the Devicemapper storage driver still must have its capacity increased in Direct-LVM mode. The thin pool can be resized while in Direct-LVM mode by following these instructions:

### Increase Size of Direct-LVM Pool (****)
1. `sudo vgextend docker /dev/newVolume`

2. `sudo lvextend -l+100%FREE -n docker/data`

1. Retrieve the {nameOfPool} (Ex. docker-8:1-123141-pool)

        sudo dmsetup status | grep pool

4. `sudo dmsetup table docker-###:##-#######-pool`

5. `sudo blockdev –getsize64 /dev/docker/data/` (confirm size)

6. `sudo dmsetup suspend docker-###:##-#######-pool && sudo dmsetup reload docker-###:##-######-pool –table ‘0 515883008 thin pool 252:0 252:1 128 32768 1 skip_block_zeroing’ && sudo dmsetup resume docker-###:##-########-pool`

#References
(*) - https://docs.docker.com/engine/installation/linux/rhel/#/install-using-the-repository

(**) - https://docs.docker.com/engine/installation/linux/linux-postinstall/

(***) - https://docs.docker.com/engine/admin/

(****) - https://docs.docker.com/engine/userguide/storagedriver/device-mapper-driver/

(*****) - https://github.com/snitm/docker/blob/master/daemon/graphdriver/devmapper/README.md