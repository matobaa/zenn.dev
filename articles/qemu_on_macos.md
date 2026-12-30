---
title: "M4MacのQEMU上にUbuntuを建てる"
emoji: "👏"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["qemu"]

published: true
---

apparmorを使いたかったが、apple container だとうまくいかなかったので、QEMUを立てた。
ちょっと道に迷ったけどうまくいったので、メモを残しておく。

```zsh
: 0. install qemu
brew install qemu
ls /opt/homebrew/bin/qemu-*
qemu-system-aarch64 --version
uname -m

: 1. download Cloud Image of ubuntu noble
curl -L -O https://cloud-images.ubuntu.com/releases/24.04/release/ubuntu-24.04-server-cloudimg-arm64.img

: 2. prepare cloud-init ISO containing config for cloud-init
mkdir -p cidata
touch cidata/meta-data
cat <<EOF > cidata/user-data
#cloud-config
users:
  - name: ubuntu
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    shell: /bin/bash
chpasswd:
  list: |
    ubuntu:ubuntu_password
  expire: False
ssh_pwauth: True
EOF
hdiutil makehybrid -o cloud-init.iso -joliet -iso -default-volume-name cidata cidata

: 3. prepare UEFI variables
cp /opt/homebrew/share/qemu/edk2-arm-vars.fd ./edk2-arm-vars.fd

: 4. execute QEMU
qemu-system-aarch64 \
  -machine virt,accel=hvf \
  -cpu host -m 2G -smp 2 \
  -drive if=pflash,format=raw,file=/opt/homebrew/share/qemu/edk2-aarch64-code.fd,readonly=on \
  -drive if=pflash,format=raw,file=./edk2-arm-vars.fd \
  -drive file=ubuntu-24.04-server-cloudimg-arm64.img,format=qcow2,if=virtio \
  -drive file=cloud-init.iso,format=raw,media=cdrom \
  -nographic

: 5. login
: username: ubuntu
: password: ubuntu_password

: 6. escape from QEMU
: Press Ctrl-A then x
```
