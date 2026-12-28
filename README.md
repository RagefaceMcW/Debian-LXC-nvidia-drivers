#!/usr/bin/env bash
# NVIDIA driver + matching CUDA toolkit for a Debian LXC on Proxmox VE 8.2+
# Run as root INSIDE THE CONTAINER:   ./nvidia-lxc-install.sh
# The host needs the same driver version loaded and the GPU passed through.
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

[[ $(systemd-detect-virt --container) == lxc ]] || die "run this inside the LXC container, not on the host"
[[ -c /dev/nvidiactl ]] || die "no GPU in this container, set up passthrough on the host first"

host=$(grep -oP 'Kernel Module.*?\s\K[0-9]+\.[0-9.]+' /proc/driver/nvidia/version 2>/dev/null | head -n1 || true)
[[ -n $host ]] && echo "Host driver: $host"
default=${host:-$DEFAULT_DRV}
read -rp "Driver version to install [$default]: " answer
select_version "${answer:-$default}"
[[ -z $host || $DRV == "$host" ]] || die "must match the host driver ($host)"
echo "Driver $DRV with CUDA $CUDA_VER"

apt-get update
apt-get install -y wget ca-certificates
wget -q --spider "$CUDA_URL" || die "CUDA download not found: $CUDA_URL"
install_ct

echo "Done. Open a new shell to get nvcc on your PATH."
