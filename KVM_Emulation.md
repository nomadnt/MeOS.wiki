It is possible to emulate MeOS node with KVM (no libvirt)

```sudo kvm -no-acpi -nographic -m 32 -net nic,model=virtio,macaddr=02:00:00:00:00:00 -net tap -drive bin/x86/openwrt-x86-kvm_guest-combined-ext4.img,if=virtio,index=0,media=disk```