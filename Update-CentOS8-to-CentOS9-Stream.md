**Troubleshooting “Failed to Synchronize Cache for Repo appstream” Error in CentOS 8**

timedatectl set-timezone "Asia/Kolkata"
dnf clean all
rm -rf /var/cache/dnf

cd /etc/yum.repos.d/

sudo sed -i 's/mirrorlist/#mirrorlist/g' /etc/yum.repos.d/CentOS-*
sudo sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-*

dnf update

**Migrate 8 to 8 Stream**

sudo dnf install centos-release-stream

sudo dnf swap centos-{linux,stream}-repos

sudo dnf distro-sync

sudo reboot

**8 Stream to 9 Stream**

dnf module disable python36 virt

dnf install https://mirror.stream.centos.org/9-stream/BaseOS/x86_64/os/Packages/centos-stream-release-9.0-22.el9.noarch.rpm https://mirror.stream.centos.org/9-stream/BaseOS/x86_64/os/Packages/centos-gpg-keys-9.0-22.el9.noarch.rpm https://mirror.stream.centos.org/9-stream/BaseOS/x86_64/os/Packages/centos-stream-repos-9.0-22.el9.noarch.rpm

dnf --releasever=9 --allowerasing --setopt=deltarpm=false distro-sync -y

rpm --rebuilddb

***Disable subscription manager. Open file /etc/yum/pluginconf.d/subscription-manager.conf and set enabled to 0***

cat /etc/redhat-release

uname -a

If not, use grubby to set the latest kernel as the default one, reboot the system and remove old kernels from CentOS 8:

***List all boot options***
grubby --info=ALL

***Reflect the desired kernel in configuration***
grubby --set-default vmlinuz-<version>.<arch>

***Make sure the index is also set in `/etc/default/grub` file***

***Regenerate boot configuration***
grub2-mkconfig -o /boot/grub2/grub.cfg

reboot

***Remove old kernels...***