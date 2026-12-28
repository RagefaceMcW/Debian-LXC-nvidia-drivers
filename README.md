nvidia-lxc-install.sh now runs inside the container. Run it there as root:

bash
chmod +x nvidia-lxc-install.sh
./nvidia-lxc-install.sh

It reads the host's driver version, offers that as the default and refuses a mismatch. Then it installs the driver libraries (no kernel module) and the matching CUDA toolkit.

The host has to be ready first, because a container can't load kernel modules. If nvidia-smi already works on the host, you only need to pass the GPU through. Run this on the host, replacing 105 with your container ID:

bash
nvidia-modprobe -c 0 -c 255 && nvidia-modprobe -u -c 0
pct set 105 -dev0 /dev/nvidia0,mode=0666 -dev1 /dev/nvidiactl,mode=0666 \
  -dev2 /dev/nvidia-uvm,mode=0666 -dev3 /dev/nvidia-uvm-tools,mode=0666
pct reboot 105

This overwrites any existing dev0 to dev3 entries, so check pct config 105 first. After a host reboot, the nvidia-uvm device may not exist until something on the host creates it. Running the first line again before starting the container fixes that.

If the host has no driver yet, install it there with NVIDIA's .run file using the --dkms option, after installing build-essential, dkms and proxmox-headers-$(uname -r).
