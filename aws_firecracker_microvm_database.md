# AWS Firecracker MicroVM Technology Knowledge Database

## Overview
Firecracker is an open-source Virtual Machine Monitor (VMM) developed by Amazon Web Services for creating and managing microVMs. It's the foundation for AWS Lambda, Fargate, and other serverless offerings.

## Core Architecture

### MicroVM Design Principles
- **Minimalist device model**: Only emulates essential devices (virtio-net, virtio-block, virtio-vsock, serial console, keyboard controller)
- **No legacy hardware**: No BIOS, no PCI bus, no USB, no VGA, no ACPI (legacy boot)
- **KVM-based isolation**: Uses Linux Kernel-based Virtual Machine for hardware virtualization
- **User-space operation**: Runs as a regular process, not a privileged daemon
- **Small TCB**: ~50 KLoC Rust code for the VMM core

### Device Emulation Set (exactly 6 devices)
1. virtio-net - Network connectivity
2. virtio-block - Storage/root filesystem
3. virtio-vsock - Guest-to-host communication channel
4. virtio-rng - Hardware random number generator
5. virtio-balloon - Memory ballooning
6. Serial UART (i8042) - Console input/output
7. Keyboard controller - Reboot command handler

### No Support For
- BIOS/UEFI firmware
- PCI bus emulation
- USB controllers
- Disk controllers (IDE/SATA/SAS)
- Graphics/GPU devices
- Sound cards
- Legacy boot devices (floppy, CDROM)
- ACPI power management
- Guest reboot (must use keyboard controller reset)

## Performance Characteristics

### Boot Time
- **Cold start**: ~125 ms (official AWS specification)
- **Warm start**: ~50 ms with snapshots
- **Pre-warmed**: Sub-50 ms with provisioned concurrency

### Memory Overhead
- **VMM footprint**: ~5 MiB per microVM
- **Total per VM**: 5 MiB VMM + guest RAM
- **Host density**: 4000+ microVMs on a single host

### Creation Rate
- **Maximum**: 150 microVMs per second per host
- **Steady state**: 100+ microVMs/host/sec

### CPU Overhead
- **Steady-state**: 1-3% per microVM
- **Per-syscall**: Zero in-guest (near-native performance)

## Supported Architectures

### Host Requirements
- Linux operating system
- KVM enabled in kernel
- Kernel version 4.14 or above
- x86_64 or ARM64 architecture with hardware virtualization (KVM, VMX/SVM)

### Guest Support
- Linux kernels 4.14+ (primary support)
- OSv guests (experimental)
- No Windows support
- Must include virtio device drivers in kernel

## Security Model

### Defense-in-Depth
1. **Hardware isolation**: EPT + VMX non-root execution
2. **Jailer process**: Second line of defense with:
   - seccomp filters (per-thread syscall allowlist)
   - cgroup resource limits
   - namespace isolation
   - UID dropping
   - chroot restrictions

### Attack Surface
- **Firecracker exposure**: ~30 device emulation surfaces
- **QEMU comparison**: ~100+ device emulation surfaces
- **Known limitations**: 
  - Microarchitectural attacks (Spectre, MDS) offer little protection
  - Recommended production host setup insufficient for tenant isolation
  - Hypervisor escape possible but difficult

### Security Best Practices
- Disable SMT (Simultaneous Multi-Threading) for tenant separation
- Disable Kernel Samepage Merging (KSM)
- Regular host and guest kernel patching
- Microcode updates
- Network firewall on host (Firecracker does no packet filtering)

## Configuration via REST API

### API Characteristics
- **Transport**: Unix domain socket
- **Protocol**: RESTful over HTTP
- **Specification**: OpenAPI 3.0
- **Schema**: `src/firecracker/swagger/firecracker.yaml`

### Configuration Endpoints
| Endpoint | Method | Description |
|---|---|---|
| `/machine-config` | PUT | Configure vCPUs, memory, CPU template |
| `/drives/` | PUT/POST | Attach root filesystem, additional drives |
| `/network-interfaces` | PUT | Configure virtio-net interfaces |
| `/actions` | PUT/POST | InstanceStart, snapshot create/load |
| `/metrics` | GET | Resource utilization metrics |
| `/snapshot/` | GET/PUT | Memory and device state snapshots |

### Typical Startup Flow
1. Start Firecracker process with API socket
2. Configure machine specs via `/machine-config`
3. Attach drives via `/drives/`
4. Configure network interfaces
5. Issue `InstanceStart` to boot
6. Monitor via `/metrics`

### Kernel Command Line (automatically generated)
- `ro` - Read-only root
- `console=ttyS0` - Serial console
- `noapic` - Disable APIC
- `reboot=k` - Reboot via keyboard controller
- `panic=1` - Panic on kernel error
- `pci=off` - Disable PCI (default)
- `root=/dev/vda` - Root device
- `virtio_mmio.device=X` - Virtio device MMIO addresses

## Storage Configuration

### Root Filesystem
- **Format**: ext4 (primary supported)
- **Device**: virtio-block, typically /dev/vda
- **Kernel option**: `root=/dev/vda1`
- **Mount options**: `rw` for read-write

### Additional Storage
- **Block devices**: virtio-blk, any slot after root
- **PMEM**: Persistent memory device (optional)
- **Snapshot**: Memory + device state preservation (< 5ms restore)

### Filesystem Limitations
- No overlay filesystems natively
- No container runtime integration inside microVM
- Orchestrator must provide rootfs image

## Networking Configuration

### Virtual Network Device
- **Type**: virtio-net
- **Transport**: MMIO (default) or PCI (with `--enable-pci`)
- **Backend**: Host TAP interface
- **Rate limiting**: Configurable per microVM

### No Support For
- vhost-net (uses kernel host path only)
- BPF/filtering inside microVM
- Multiple IP addresses per interface (single IP)
- IPv6 (limited support)
- DNS resolution inside microVM (must use host resolver)
- Port forwarding/NAT (must be handled by host)

### Network Setup Requirements
- Host must create TAP interface
- Bridge to physical/network network
- IP address allocation
- Firewall rules (Firecracker does no packet filtering)
- MTU configuration (typically 9000 for jumbo frames)

## MicroVM Lifecycle

### Creation States
1. **Configuring**: API calls to set up machine, drives, network
2. **Booting**: Kernel initialization, device enumeration
3. **Running**: microVM operational, executing workload
4. **Snapshotting**: Memory + state freeze and save
5. **Restoring**: Load snapshot, resume execution

### Operations
- **Snapshot/create**: Pause and save microVM state (< 5ms for pre-warmed)
- **Snapshot/load**: Restore from saved state
- **Metrics**: Real-time resource utilization
- **Rate limiting**: Per-microVM network/storage throttling

### Termination
- Graceful shutdown through serial console
- Abrupt kill possible (no guest OS cleanup)
- Memory snapshot possible before termination

## Use Cases (Primary)

### Ideal Fit
- **Serverless/FaaS**: AWS Lambda, Fargate
- **Untrusted multi-tenant code**
- **Agent sandboxes** (build execution, security testing)
- **Short-lived workloads** (CI/CD, scanning, validation)
- **Maximum density required** scenarios

### Secondary Fit
- **Development sandboxes**
- **CI/CD environments**
- **Security testing/isolated execution**
- **Temporary workloads** where container isolation isn't sufficient

### Not Recommended For
- **Traditional long-running servers**
- **Complex hardware access** (GPU, specialized devices)
- **Workloads needing broad device emulation**
- **Windows guests**
- **Persistent state without snapshots**
- **Workloads requiring ACPI/PMI**

## Comparison with Alternatives

### vs. Traditional VMs (QEMU/KVM)
| Aspect | Firecracker | Traditional VM |
|---|---|---|
| Boot time | ~125 ms | seconds to minutes |
| Memory overhead | 5 MiB | hundreds of MiB |
| Device emulation | 6 devices | 100+ devices |
| Density | 4000+ per host | dozens per host |
| Attack surface | Minimal | Large |
| Flexibility | Low | High |
| Use case | Serverless, sandboxing | General purpose VMs |

### vs. Containers (runc)
| Aspect | Firecracker | Container |
|---|---|---|
| Isolation | Hardware virtualization | Kernel namespaces/cgroups |
| Attack surface | Minimal (reduced device model) | Larger (shared kernel) |
| Boot time | ~125 ms | Instant |
| Memory overhead | 5 MiB + guest RAM | Near zero |
| GC compatibility | Not directly compatible | Native |
| Security | Strong (hardware boundary) | Weaker (kernel boundary) |
| Image compatibility | Custom kernel+rootfs | Any OCI image |

### vs. Kata Containers
| Aspect | Firecracker | Kata Containers |
|---|---|---|
| Boot time | ~125 ms | 150-300 ms |
| Orchestration | DIY (REST API) | Kubernetes RuntimeClass |
| Device support | Minimal (6 devices) | Broad (QEMU emulation) |
| Kubernetes native | No | Yes |
| Complexity | High (self-hosted) | Low (platform abstracted) |
| Density | Higher | Lower |
| Use case | Serverless, custom | Enterprise Kubernetes |

### vs. gVisor
| Aspect | Firecracker | gVisor |
|---|---|---|
| Isolation type | Hardware VM | User-space kernel (syscall interception) |
| Boot time | ~125 ms | ~50-100 ms |
| Memory overhead | 5 MiB | 50-100 MB |
| Syscall compatibility | Full | ~70% |
| Host requirement | KVM + Linux | No KVM needed |
| Workload type | Any Linux workload | CPU-bound, limited I/O |
| Persistence | Snapshots supported | Limited |

## Deployment Considerations

### Infrastructure Requirements
1. **Host server**: Bare metal or dense virtualization host
2. **KVM**: Enabled in Linux kernel (4.14+)
3. **Firecracker binary**: Rust-compiled VMM process
4. **Kernel image**: Uncompressed vmlinux (32-100 MB typical)
5. **Root filesystem**: ext4 image (custom built for microVM)
6. **Network**: Host TAP bridges, firewall rules
7. **Storage**: Block devices for rootfs images

### Orchestrator Integration
- **Required**: Custom orchestration layer needed
- **Not supported**: libvirt, virt-manager, cloud-init out-of-the-box
- **Preferred**: Custom REST API client, or use Kata Containers/Firecracker-containerd

### Rate Limiting
- **Built-in**: Firecracker provides rate limiters
- **Configurable**: Network bandwidth, IOPS, microVM creation rate
- **Purpose**: Prevent resource exhaustion at scale

## Limitations & Known Issues

### Intentional Omissions (by design)
No support for these on-purpose to reduce attack surface:
- No BIOS/UEFI (simplified boot process)
- No PCI bus (reduces escape vectors)
- No USB (prevents device-based attacks)
- No legacy devices (floppy, parallel, etc.)
- No ACPI (simplified power management)
- No guest reboot mechanism (use keyboard controller)
- No container runtime inside guest
- No graphics/GPU support
- No sound/audio devices
- No PCIe passthrough
- No VFIO device assignment

### Operational Limitations
- **No persistent state**: Must use snapshots for state preservation
- **Custom images required**: Cannot use generic OCI images
- **Networking complex**: Must configure host TAP bridges manually
- **No DNS inside guest**: Resolve through host
- **Limited storage**: Only virtio-block devices supported
- **No live migration**: (early work, not production-ready)
- **Limited debugging**: Minimal console output via serial

### Security Limitations
- **Microarchitectural attacks**: Spectre, MDS offer little protection
- **Neighbor isolation**: Recommended host setup insufficient for multi-tenant
- **Jailer dependencies**: Must run through jailer for multi-tenant security
- **Kernel attacks**: Guest kernel compromise affects host via KVM

## Getting Started Checklist

### Minimum Requirements
- [ ] Linux host with KVM enabled (kernel 4.14+)
- [ ] Firecracker binary downloaded
- [ ] Custom kernel image (vmlinux, uncompressed)
- [ ] Custom root filesystem (ext4, virtio-driven)
- [ ] Host TAP bridge configured
- [ ] REST API client (curl, Python, etc.)
- [ ] Rate limiter configuration
- [ ] Security hardening (disable SMT, KSM, apply microcode)

### First MicroVM Flow
1. Start firecracker with API socket
2. PUT /machine-config {vCPU count, memory, CPU template}
3. PUT /drives {root filesystem path, is_root_device=true}
4. PUT /network-interfaces {bridge, MAC, rate limit}
5. PUT /actions {InstanceStart}
6. Verify via GET /metrics
7. SSH to serial console (console=ttyS0)

### Production Readiness
- [ ] SMT disabled on host
- [ ] KSM disabled on host
- [ ] Host kernel and microcode patched
- [ ] Firewall rules configured
- [ ] Monitoring/metrics setup
- [ ] Snapshot strategy defined
- [ ] Rate limiting tuned
- [ ] Orchestrator integration tested

## References & Sources

### Primary Sources
- Firecracker GitHub: https://github.com/firecracker-microvm/firecracker
- AWS Open Source Blog: https://aws.amazon.com/blogs/opensource/firecracker-open-source-secure-fast-microvm-serverless
- Firecracker Documentation: https://firecracker-microvm.github.io
- OpenAPI Specification: https://raw.githubusercontent.com/firecracker-microvm/firecracker/main/src/firecracker/swagger/firecracker.yaml

### Research & Analysis
- "Microarchitectural Security of AWS Firecracker VMM" (arXiv:2311.15999)
- NSDI 2022 Firecracker evaluation
- Kata Containers integration documentation
- gVisor vs Firecracker comparisons

### Tools & Integrations
- firecracker-containerd: Kubernetes integration
- firectl: Command-line microVM launcher
- Packer: Image building (with Firecracker post-processor)
- Custom REST API clients for orchestration