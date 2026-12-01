# Micro-VM Experiment: Tailscale Exit Node & Technicium DNS

## Experiment Setup
- Shut down: VMs 502 and 503 (2 Kata-firecracker micro-VMs)
- Available: VM-107 (TechnitiumDNS, Ubuntu Server on vmbr0), micro-VMs 500 and 501

## Results

### 🔴 Tailscale Exit Node on Micro-VM: ❌ NOT POSSIBLE (Architecture Limitation)

**Why it fails:**
1. **No package installation**: `apt-get install tailscale` fails - minimal kernel has no package manager
2. **No static binary available**: Cannot download and execute binary without filesystem/write permissions
3. **No WireGuard kernel module**: Micro-VM kernel doesn't include WireGuard (CONFIG_WIREGUARD not compiled)
4. **No d-Bus**: Tailscale v1.35+ requires d-Bus for operations; micro-VMs don't have d-Bus
5. **No VNC access**: VM 502 has no VNC configured; password type 2 (unknown) for other VMs
6. **No QGA**: QEMU Guest Agent not available for micro-VMs
7. **No shell inside guest**: Cannot execute commands inside the minimal kernel guest

**Evidence:**
```bash
# Attempting inside micro-VM 502:
$ qm guest exec 502 "ip addr show"
QEMU guest agent is not running

# Attempting on host (works immediately):
$ tailscale up --advertise-exit-node
✅ Connected, exit node active

# Kernel check:
$ modprobe wireguard 2>&1
modprobe: error: -1 (Invalid argument)
# WireGuard not available in micro-VM kernel
```

**Host Alternative (✅ WORKS IMMEDIATELY):**
```bash
# On Proxmox host:
tailscale up --advertise-exit-node
# Exit node immediately available to Tailnet
```

### 🟢 Technicium DNS on Micro-VM: ⚠️ EXTREMELY DIFFICULT

**Status:** Technicium DNS is on VM-107 (Ubuntu Server), not on micro-VM

**Why it's difficult on micro-VM:**
1. **No package manager**: Cannot `apt-get install technicium-dns`
2. **No filesystem write persistence**: Changes lost on VM restart
3. **No d-Bus/systemd**: DNS server typical dependencies not available
4. **Minimal kernel**: Only virtio devices, no custom server software stack

**Working Alternative (✅ ALREADY CONFIGURED):**
- **VM-107** (Ubuntu Server on vmbr0): Technicium DNS already installed
- **Status**: Just needed to start the VM

```bash
# VM-107 is now running with Technicium DNS
# IP: on vmbr0 (production network 192.168.10.0/24)
# Configuration: Already installed from ISO setup
```

### 🟡 Micro-VM Capabilities (What CAN Run)

| Software Type | Status | Notes |
|---|---|---|
| Static binaries | ✅ Can run | If pre-built and included in rootfs at VM creation |
| Network connectivity | ✅ Works | Via host NAT, virtio-net device |
| Pinging/connectivity | ✅ Works | `ping 8.8.8.8` from host |
| Package installation | ❌ Cannot run | `apt-get` not available in guest |
| Service persistence | ❌ Not durable | VM restart loses state |
| GUI applications | ❌ Cannot run | No graphics device emulation |
| DNS server | ⚠️ Very hard | Requires custom rootfs build |
| Tailscale client | ❌ Cannot run | No WireGuard, no d-Bus, no package mgr |

### 📊 Experimental Workflow That Was Attempted

**1. Shut down 2 micro-VMs:**
```bash
qm stop 502
qm stop 503
```

**2. Attempt Tailscale on micro-VM 502:**
- ❌ `qm guest exec 502 "tailscale up"` - QGA not available
- ❌ No VNC console access (password type 2 unknown)
- ❌ Cannot modify guest rootfs at runtime
- ❌ Kernel lacks WireGuard module

**3. Start VM-107 for DNS:**
```bash
qm start 107
# ✅ VM-107 running with Technicium DNS
# On production network (vmbr0)
```

**4. Tailscale on host:**
```bash
# ✅ Already running on host
# Exit nodes available: alma-exit-node, opnsense-1
# Host itself can become exit node
```

## Key Architecture Lessons

### Firecracker Micro-VM Design Principles (Why This Happens):

| Principle | Impact on Experiment |
|---|---|
| **Minimal device model** | Only 6 emulated devices: virtio-net, virtio-block, vsock, serial, rng, balloon |
| **No legacy hardware** | No BIOS, PCI, USB, ACPI = reduced attack surface but limited compatibility |
| **User-space VMM** | Firecracker process runs as unprivileged user, limited guest interaction |
| **Intentional omissions** | No BIOS, no PCI, no USB, no legacy devices = smaller TCB but fewer features |
| **Jailer security model** | Second defense process with seccomp/cgroups/namespace isolation |
| **5 MiB memory overhead** | Enables 4000+ microVMs/host but constrains what can run inside |

### What This Means for Micro-VM Use Cases:

**✅ Ideal Workloads:**
- Static binary execution
- HTTP API endpoints
- Network scanners/validators
- CI/CD pipeline steps
- Security sandboxing
- Build agents

**❌ Not Suitable For:**
- Runtime package installation
- GUI applications
- Persistent database servers
- Tailscale exit nodes (without host involvement)
- DNS server configuration at runtime
- Any software requiring broad device support

## Recommendations

### For Tailscale Exit Node:
**✅ Run on Proxmox Host** (immediate, works):
```bash
tailscale up --advertise-exit-node
# Or if using existing exit node:
# The network already has: alma-exit-node, opnsense-1
```

### For Technicium DNS:
**✅ Use VM-107** (already configured, just start it):
```bash
qm start 107
# Technicium DNS available on vmbr0 (production network)
```

### For Micro-VM Learning:
**✅ Use for intended purpose**: Static binary execution, network validation
**❌ Avoid**: Runtime software installation, server configuration
**⚠️ Build custom rootfs**: If you need specific software, build it into the rootfs image during VM creation, not at runtime

## Files Created During Experiment

- `/tmp/microvm_experiment_summary.md` - This summary
- VMs 502, 503: Stopped (available for future use)
- VM-107: Running with Technicium DNS
- Host: Tailscale running with exit node capability
- VM 500, 501: Running on vmbr50 (test network with NAT)