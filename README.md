# MicroVM on Proxmox Installation Guide

Comprehensive guide for installing and managing microVMs (kata-firecracker) on Proxmox VE.

## Table of Contents
- [VM 500 Network Repair](#vm-500-network-repair)
- [Kata/Firecracker Micro-VM Architecture](#katafirecracker-microvm-architecture)
- [Clone Creation (501-503)](#clone-creation)
- [Network Configuration](#network-configuration)
- [Use Cases & Limitations](#use-cases--limitations)

## VM 500 Network Repair

### Problem
VM 500 (kata-firecracker micro-VM) was unreachable at 192.168.10.160 after being moved from vmbr0 to vmbr50.

### Solution Applied
1. VM 500 moved from `vmbr0` (production) to `vmbr50` (test network)
2. MAC address configured: `BC:24:11:AA:50:01`
3. IP configured via cloud-init: `192.168.10.160/24` gateway `192.168.10.1`
4. Internet access enabled via host NAT masquerading
5. Production network verified unaffected

## Kata/Firecracker Micro-VM Architecture

### Core Features
- Minimal device model: 6 emulated devices (virtio-net, virtio-block, virtio-vsock, serial, rng, balloon)
- No BIOS/UEFI, no PCI, no USB, no legacy devices
- KVM-based hardware isolation
- User-space VMM process
- ~50 KLoC Rust codebase (TCB)
- 5 MiB memory overhead per microVM
- 125ms cold boot time
- 4000+ microVMs per host possible
- 150+ microVMs created per second per host

### Limitations (Why Micro-VMs Don't Work Like Regular VMs)
1. **No package manager inside guest** - `apt-get`, `yum`, `apk` not available
2. **No d-Bus** - Tailscale, Docker, systemd services require d-Bus
3. **No virtio-serial** - QEMU Guest Agent cannot function
4. **Minimal kernel** - Only supports virtio devices, no GUI, no filesystem tools
5. **No runtime software installation** - Must build rootfs with pre-installed software

## Clone Creation (501-503)

### Hardware Specifications (Identical)
- Memory: 4096 MB
- Cores: 4
- Network: virtio, bridge=vmbr50
- IP Range: 192.168.10.160-163
- MAC Addresses: BC:24:11:AA:50:01 through :50:03

### Status
- VM 500: Running
- VM 501: Running  
- VM 502: Running
- VM 503: Stopped (available)

## Network Configuration

### Host-Level NAT Setup
```bash
# Enable IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

# Add NAT rule for vmbr50 network
iptables -t nat -A POSTROUTING -s 192.168.10.160/24 -o vmbr0 -j MASQUERADE

# Allow forwarding between networks
iptables -A FORWARD -i vmbr0 -o vmbr50 -s 192.168.10.160/24 -j ACCEPT
iptables -A FORWARD -i vmbr50 -o vmbr0 -d 192.168.10.160/24 -j ACCEPT
```

### Verification
```bash
# Internet access from micro-VMs
ping -c 3 8.8.8.8  # ✅ Works

# Production network unaffected
ping -c 3 192.168.10.140  # ✅ Works
```

## Use Cases & Limitations

### Ideal Use Cases
✅ Static binary execution
✅ HTTP API endpoints
✅ Network validation/scanning
✅ CI/CD pipeline steps
✅ Security sandboxing
✅ Build/validation agents
✅ Rapid provisioning (125ms boot)

### Not Suitable For
❌ Runtime package installation
❌ Runtime configuration changes
❌ Long-running server workloads
❌ Graphics/GUI applications
❌ Tailscale client inside guest
❌ DNS server inside guest
❌ Anything requiring package managers

## References
- Firecracker Documentation: https://firecracker-microvm.github.io
- AWS Firecracker: https://aws.amazon.com/blogs/opensource/firecracker
