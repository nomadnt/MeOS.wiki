It is possible to emulate MeOS node with KVM (no libvirt)

```
IMAGE="${1:-bin/x86/openwrt-x86-kvm_guest-combined-ext4.img}"
MACADDR="02:FF:FF:FF:FF:FF"
MEMORY=${2:-32}

sudo kvm -no-acpi -nographic -m $MEMORY -net nic,model=virtio,macaddr=$MACADDR -net tap -drive $IMAGE,if=virtio,index=0,media=disk
```