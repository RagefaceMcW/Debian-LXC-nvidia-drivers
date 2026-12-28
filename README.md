#!/usr/bin/env bash
# NVIDIA driver + matching CUDA toolkit for a Debian LXC on Proxmox VE 8.2+
# Run as root on the PROXMOX HOST:   ./nvidia-lxc-install.sh <CTID>
set -euo pipefail

DEFAULT_DRV=580.196.11
CACHE=/root/nvidia-cache

die() { echo "ERROR: $*" >&2; exit 1; }
[[ $EUID -eq 0 ]] || die "run as root"

# sets DRV, RUN, CUDA_VER, CUDA_DIR and CUDA_URL
select_version() {
  DRV=$1
  [[ $DRV =~ ^[0-9]+\.[0-9]+(\.[0-9]+)?$ ]] || die "'$DRV' is not a driver version"
  case ${DRV%%.*} in
    550) CUDA_VER=12.4.1 suffix=_550.54.15 ;;
    570) CUDA_VER=12.8.1 suffix=_570.124.06 ;;
    575) CUDA_VER=12.9.1 suffix=_575.57.08 ;;
    580) CUDA_VER=13.0.2 suffix=_580.95.05 ;;
    590) CUDA_VER=13.1.1 suffix=_590.48.01 ;;
    595) CUDA_VER=13.2.1 suffix=_595.58.03 ;;
    610) CUDA_VER=13.3.1 suffix=_610.43.02 ;;
    615) CUDA_VER=13.4.3 suffix= ;;
    620) CUDA_VER=13.5.1 suffix= ;;
    *) die "no CUDA mapping for driver branch ${DRV%%.*} (known: 550 570 575 580 590 595 610 615 620)" ;;
  esac
  RUN=NVIDIA-Linux-x86_64-${DRV}.run
  CUDA_DIR=/usr/local/cuda-${CUDA_VER%.*}
  CUDA_URL=https://developer.download.nvidia.com/compute/cuda/$CUDA_VER/local_installers/cuda_${CUDA_VER}${suffix}_linux.run
}

fetch_driver() {
  mkdir -p "$CACHE"
  [[ -s $CACHE/$RUN ]] && return
  wget -O "$CACHE/$RUN.part" "https://us.download.nvidia.com/XFree86/Linux-x86_64/$DRV/$RUN" ||
  wget -O "$CACHE/$RUN.part" "https://us.download.nvidia.com/tesla/$DRV/$RUN" ||
    die "driver download failed"
  mv "$CACHE/$RUN.part" "$CACHE/$RUN"
}

# ---------------- inside the container ----------------
install_ct() {
  export DEBIAN_FRONTEND=noninteractive
  apt-get update
  apt-get install -y wget ca-certificates kmod build-essential

  fetch_driver
  sh "$CACHE/$RUN" --silent --no-kernel-modules

  local cuda="$CACHE/${CUDA_URL##*/}"
  if [[ ! -x $CUDA_DIR/bin/nvcc ]]; then
    wget -c -O "$cuda" "$CUDA_URL"
    # toolkit only, so it can't replace the driver; --override skips the distro check
    sh "$cuda" --silent --toolkit --override
    rm -f "$cuda"
  fi

  cat > /etc/profile.d/cuda.sh <<EOF
export PATH=$CUDA_DIR/bin:\$PATH
EOF
  echo "$CUDA_DIR/lib64" > /etc/ld.so.conf.d/cuda.conf
  ldconfig

  nvidia-smi
  $CUDA_DIR/bin/nvcc --version
}

if [[ ${1:-} == --in-container ]]; then select_version "$2"; install_ct; exit; fi

# ---------------- on the Proxmox host ----------------
command -v pct >/dev/null || die "run this on the Proxmox host"
CTID=${1:-}
[[ -n $CTID ]] || die "usage: $0 <CTID>"
pct config "$CTID" >/dev/null || die "container $CTID not found"

read -rp "Driver version to install [$DEFAULT_DRV]: " answer
select_version "${answer:-$DEFAULT_DRV}"
echo "Driver $DRV with CUDA $CUDA_VER"

apt-get update
apt-get install -y build-essential dkms wget pciutils "proxmox-headers-$(uname -r)"
lspci | grep -qi nvidia || die "no NVIDIA GPU found (is it bound to a VM?)"

printf 'blacklist nouveau\noptions nouveau modeset=0\n' > /etc/modprobe.d/blacklist-nouveau.conf
if lsmod | grep -q '^nouveau'; then
  update-initramfs -u -k all
  echo "nouveau is loaded. Reboot the host, then run this script again."
  exit 0
fi

# download first and check the CUDA link, so a typo fails before anything changes
fetch_driver
wget -q --spider "$CUDA_URL" || die "CUDA download not found: $CUDA_URL"
if [[ $(cat /sys/module/nvidia/version 2>/dev/null) != "$DRV" ]]; then
  if pct status "$CTID" | grep -q running; then pct shutdown "$CTID" --forceStop 1; fi
  sh "$CACHE/$RUN" --silent --dkms ||
    die "driver install failed, see /var/log/nvidia-installer.log"
fi

loaded=$(cat /sys/module/nvidia/version 2>/dev/null || true)
if [[ -n $loaded && $loaded != "$DRV" ]]; then
  echo "Driver $loaded is still loaded. Reboot the host, then run this script again."
  exit 0
fi

# create the device nodes at every boot, before containers start
cat > /etc/systemd/system/nvidia-devnodes.service <<'EOF'
[Unit]
Description=Create NVIDIA device nodes
Before=pve-guests.service

[Service]
Type=oneshot
ExecStart=/usr/bin/nvidia-modprobe -c 0 -c 255
ExecStart=/usr/bin/nvidia-modprobe -u -c 0
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now nvidia-devnodes.service
nvidia-smi

# pass the devices through, using free devN slots
for dev in /dev/nvidia[0-9]* /dev/nvidiactl /dev/nvidia-uvm /dev/nvidia-uvm-tools; do
  [[ -c $dev ]] || continue
  pct config "$CTID" | grep -Eq "^dev[0-9]+: (path=)?$dev(,|$)" && continue
  i=0
  while pct config "$CTID" | grep -q "^dev$i:"; do i=$((i+1)); done
  pct set "$CTID" "-dev$i" "$dev,mode=0666"
done

# restart so the container sees the devices, then install inside it
if pct status "$CTID" | grep -q running; then pct shutdown "$CTID" --forceStop 1; fi
pct start "$CTID"
sleep 10
pct exec "$CTID" -- mkdir -p "$CACHE"
pct push "$CTID" "$CACHE/$RUN" "$CACHE/$RUN"
pct push "$CTID" "$(readlink -f "$0")" /root/nvidia-lxc-install.sh --perms 755
pct exec "$CTID" -- /root/nvidia-lxc-install.sh --in-container "$DRV"

echo "Done. Driver $DRV and CUDA $CUDA_VER are installed."
