# MicroVM on Proxmox Installation Guide

## VM 500 Network Repair
- Moved VM 500 from vmbr0 (production) to vmbr50 (test network)
- MAC address BC:24:11:AA:50:01 configured on tap500i0
- IP configured: 192.168.10.160/24 via cloud-init
- Internet access enabled via host NAT masquerading
- Production network fully unaffected

## Kata/Firecracker Micro-VM Clones (501-503)
- 3 additional micro-VMs created with identical hardware specs
- All running on vmbr50 test network
- Internet access via shared NAT
- Hardware: 4096 MB memory, 4 cores, vmbr50 network

## Network Configuration
- IP Forwarding: Enabled on host
- NAT Rule: MASQUERADE 192.168.10.0/24 → vmbr0
- Forwarding rules: vmbr50 ↔ vmbr0 allowed
- Verified: ping 8.8.8.8 works, ping 192.168.10.140 works

## Firecracker Architecture Documentation
- Minimal device model: only 6 emulated devices
- No BIOS/UEFI, no PCI, no USB, no legacy devices
- KVM-based isolation with ~50 KLoC Rust TCB
- Performance: ~125ms boot, <5 MiB overhead, 150+ microVMs/sec
- Security: Hardware isolation + jailer (seccomp + cgroups + namespaces)
- Supported architectures: x86_64, ARM64 with hardware virtualization

## Use Cases
✅ Ideal: Static binary execution, HTTP API endpoints, 
     CI/CD pipeline steps, security sandboxing, CI/CD
❌ Not suitable: Runtime package installation, GUI apps,     persistent databases, Tailscale exit nodes at runtime

## Micro-VM Limitations
- No package manager inside guest (apt-get/yum not available)
- No d-Bus or systemd in minimal kernel
- No virtio-serial channel for QGA
- No guest OS package management possible
- Custom rootfs must be built before VM creation
- Intended for short-lived, stateless workloads
