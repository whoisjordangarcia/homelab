1. Install the following packages

```
cat /proc/cpuinfo | grep -g "vmx|svm"
nano /etc/default/grub

- Change GRUB_CMDLINE_LINUX_DEFAULT="quiet"

Intel GPU: GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on iommu=pt pcie_acs_override=downstream,multifunction nofb nomodeset video=vesafb:off,efifb:off"

AMD GPU: GRUB_CMDLINE_LINUX_DEFAULT="quiet amd_iommu=on iommu=pt pcie_acs_override=downstream,multifunction nofb nomodeset video=vesafb:off,efifb:off"

update-grub
reboot

dmesg | grep -i "IOMMU enable"
lspci -nn | grep -i vga
lspci -nn | grep -i audio

nano /etc/modules

- Add these to that file:
	vfio
	vfio_iommu_type1
	vfio_pci
	vfio_virqfd

echo "options vfio_iommu_type1 allow_unsafe_interrupts=1" > /etc/modprobe.d/iommu_unsafe_interrupts.conf
echo "options kvm ignore_msrs=1" > /etc/modprobe.d/kvm.conf
echo "blacklist radeon" >> /etc/modprobe.d/blacklist.conf
echo "blacklist nouveau" >> /etc/modprobe.d/blacklist.conf
echo "blacklist nvidia" >> /etc/modprobe.d/blacklist.conf

lspci -nn | grep -i vga
lspci -nn | grep -i audio
echo "options vfio-pci ids=0000:0000, 0000:0000, 0000:0000 disable_vga=1" > /etc/modprobe.d/vfio.conf
update-initramfs -u
reboot

apt install build-essential software-properties-common make -y
update-initramfs -u

apt update install pve-headers-$(uname -r)

wget https://ftp.debian.org/debian/pool/non-free-firmware/f/firmware-nonfree/firmware-amd-graphics_20250613-1_all.deb
dpkg -x firmware-amd-graphics_20250613-1_all.deb firmware-amd-graphcs
cp -r firmware-amd-graphics/lib/firmware/* /lib/firmware/

# fixes amd reset debug
apt install git dkms build-essential
git clone https://github.com/gnif/vendor-reset.git
cd vendor-reset
dkms install .
echo "vendor-reset" >> /etc/modules
update-initramfs -k all -u


echo "options vfio-pci ids=1002:67df,1002:aaf0" >> /etc/modprobe.d/vfio.conf
# For AMD
echo "softdep radeon pre: vfio-pci" >> /etc/modprobe.d/vfio.conf
echo "softdep amdgpu pre: vfio-pci" >> /etc/modprobe.d/vfio.conf

reboot



```

https://github.com/isc30/ryzen-gpu-passthrough-proxmox

References

- https://forum.proxmox.com/threads/amd-gpu-firmware-bios-missing-amdgpu-fatal-error.134739/
- https://www.youtube.com/watch?v=XAa_qpNmzZs
