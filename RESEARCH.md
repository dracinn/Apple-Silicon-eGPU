# Research Sources

This project uses the Apple Silicon Linux repositories already being watched for the broader M-series Linux development work as upstream research sources. They are reference material for architecture, device bring-up, kernel changes, boot/runtime behavior, and downstream integration.

## Current upstream picture

As of October 2026, Apple M1 PCIe and DART support are established Linux platform capabilities, while Apple USB4/Thunderbolt support remains active development work. Asahi's M1 support matrix lists PCIe from Linux 5.16 and DART from 5.15, while Thunderbolt and DP Alt Mode remain WIP. Aurora's current M1 notes likewise describe PCIe host support as configured while USB4/Thunderbolt remains driver/development work.

A September 2026 kernel series adds initial USB4/Thunderbolt support for Apple M1/M2/M3 SoCs. It describes Apple ACIO as containing the USB4 router, NHI and DART, with those functions dynamically populated around the ACIO co-processor. This is a major dependency for an Apple Silicon eGPU path because the external PCIe transport cannot be treated as a conventional PC Thunderbolt root complex.

### Weekly upstream watch — 2026-12-14 (2026-12-07 to 2026-12-14)

- **USB4/Thunderbolt & PCIe tunnel lifecycle (`aurora-silicon/linux`):**
  - Merged [aurora-silicon/linux#5332](https://github.com/aurora-silicon/linux/pull/5332) (closes [#5299](https://github.com/aurora-silicon/linux/issues/5299)): s2idle on a port with an active PCIe tunnel now takes native CIO sleep (draining/resetting the tunnel, power-cycling the router and PHY, and retraining PCIe on wake) instead of dropping the eGPU and wedging the host.
  - Merged [aurora-silicon/linux#5411](https://github.com/aurora-silicon/linux/pull/5411): fixes a `tb->lock` / `pcie_tunnel_lock` / `pci_rescan_remove_lock` lock-order cycle exposed during eGPU s2idle testing.
  - Merged [aurora-silicon/linux#5927](https://github.com/aurora-silicon/linux/pull/5927) and [#5921](https://github.com/aurora-silicon/linux/pull/5921): quiesce asynchronous CIO and Apple PCIe workers and sleep notifiers during shutdown, reboot, and teardown.
  - Merged [aurora-silicon/linux#5236](https://github.com/aurora-silicon/linux/pull/5236) (notify host link loss before peer discovery so Dead End ports restart), [#3959](https://github.com/aurora-silicon/linux/pull/3959) (stop waiting ~34 s on wake for a CIO peer unplugged during sleep), [#5799](https://github.com/aurora-silicon/linux/pull/5799) (defer link checks while the port lock is busy during PCI removal), [#5766](https://github.com/aurora-silicon/linux/pull/5766) (time ACIO reset retries at startup), and [#6133](https://github.com/aurora-silicon/linux/pull/6133) (expose standby domains while ACIO ports are idle).
  - Open [aurora-silicon/linux#3960](https://github.com/aurora-silicon/linux/pull/3960): treat a router disappearing mid-tunnel-replay during CIO wake as an unplug instead of panicking.
- **PCIe host, BARs, MSI, and external-device classification (`aurora-silicon/linux`):**
  - Merged [aurora-silicon/linux#5117](https://github.com/aurora-silicon/linux/pull/5117): scopes tunneled PCIe-C bus tuning (ASPM, MRRS clamping, CTO) to `pci_is_display()` endpoints on `t6050_pciec_hw`.
  - Merged [aurora-silicon/linux#5760](https://github.com/aurora-silicon/linux/pull/5760) and [#5807](https://github.com/aurora-silicon/linux/pull/5807): route PCIe-C MSIs per die on M3 Ultra (`T6032`) and M5 Pro/Max (`T6050`).
  - Open [aurora-silicon/linux#2992](https://github.com/aurora-silicon/linux/pull/2992): marks PCI devices below a DT `external-facing` port as untrusted and removable on arm64 (enabling strict DMA domains and kernel removable-device classification without ACPI).
  - Open [aurora-silicon/linux#4249](https://github.com/aurora-silicon/linux/pull/4249) (`pci=noiovbars` to stop SR-IOV VF BARs from exhausting bounded Apple tunnel bridge windows) and [#3592](https://github.com/aurora-silicon/linux/pull/3592) (performance MPS policy for Apple PCIe tunnel hierarchies that otherwise remain at 128-byte TLPs).
- **DART/IOMMU & DMA (`aurora-silicon/linux`, `aurora-silicon/u-boot`):**
  - Merged [aurora-silicon/linux#5594](https://github.com/aurora-silicon/linux/pull/5594): gates a port's DART commands before `apple_pcie_shutdown()` parks the port, fixing reboot SError panics from deferred DMA flush-queue TLB invalidations.
  - Merged [aurora-silicon/linux#3310](https://github.com/aurora-silicon/linux/pull/3310) (fail closed when DART unmap TLB retirement fails) and [#5885](https://github.com/aurora-silicon/linux/pull/5885) (validate stream maps and preserve high SID roots).
  - Merged [aurora-silicon/linux#4251](https://github.com/aurora-silicon/linux/pull/4251): removes the macOS ADT `apple,dma-range` on `T6040` PCIe-C DARTs so tunneled PCIe endpoints use the full 42-bit IOVA window (unblocking 32-bit/40-bit DMA allocations).
  - Open [aurora-silicon/linux#3962](https://github.com/aurora-silicon/linux/pull/3962) (release USB4 port DART clock protection on unplug across all SoCs, fixing post-sleep unplug hangs on J713) and [#2991](https://github.com/aurora-silicon/linux/pull/2991) (reuse PCIe RID-to-SID slots on re-enable).
  - Merged [aurora-silicon/u-boot#96](https://github.com/aurora-silicon/u-boot/pull/96) (bounds `apple_dart` TLB flush wait and propagates map failures) and [#65](https://github.com/aurora-silicon/u-boot/pull/65) (defers PCIe init until USB init at boot); open [#107](https://github.com/aurora-silicon/u-boot/pull/107) (DART DVA bounds/lifetimes) and [#108](https://github.com/aurora-silicon/u-boot/pull/108) (`pcie_apple` removal `devm_kzalloc` free fix).
- **AMD eGPU enablement & diagnostic precedents (`aurora-silicon/linux`):**
  - Open [aurora-silicon/linux#4068](https://github.com/aurora-silicon/linux/pull/4068): returns `-EPERM` from `amdgpu_mode_dumb_mmap()` behind non-posted VRAM BARs (`IORESOURCE_MEM_NONPOSTED`) when display scanout cannot use GTT (fixing `plymouthd` `SIGBUS` on boot) and guards a spurious HDMI vendor infoframe warning; observed with an RX 7900 XTX (`1002:744c`) over Thunderbolt on J413 (M2 MacBook Air).
  - Diagnostic precedent (NVIDIA/Nouveau, out of scope as a target): merged [aurora-silicon/linux#5134](https://github.com/aurora-silicon/linux/pull/5134) (PCI surprise-removal teardown hardening; tracking open eGPU reboot-panic issue [#4767](https://github.com/aurora-silicon/linux/issues/4767)) and [#5116](https://github.com/aurora-silicon/linux/pull/5116) (16 KiB `PAGE_SIZE` non-coherent arm64 DMA sync fixes).
- **Device-tree & other watched sources:**
  - Merged USB4/PCIe-C DT enablement across M3 Ultra / M4 / M5 / M6 boards in `aurora-silicon/linux` ([#3630](https://github.com/aurora-silicon/linux/pull/3630), [#5016](https://github.com/aurora-silicon/linux/pull/5016), [#5049](https://github.com/aurora-silicon/linux/pull/5049), [#5248](https://github.com/aurora-silicon/linux/pull/5248), [#5311](https://github.com/aurora-silicon/linux/pull/5311), [#5767](https://github.com/aurora-silicon/linux/pull/5767), [#5780](https://github.com/aurora-silicon/linux/pull/5780), [#5787](https://github.com/aurora-silicon/linux/pull/5787), [#5790](https://github.com/aurora-silicon/linux/pull/5790), [#5798](https://github.com/aurora-silicon/linux/pull/5798), [#5801](https://github.com/aurora-silicon/linux/pull/5801), [#5803](https://github.com/aurora-silicon/linux/pull/5803), [#5811](https://github.com/aurora-silicon/linux/pull/5811), [#5816](https://github.com/aurora-silicon/linux/pull/5816)) plus T8103 ATC PHY recovery ([#6187](https://github.com/aurora-silicon/linux/pull/6187)).
  - `ublue-os/bazzite`: open [ublue-os/bazzite#2155](https://github.com/ublue-os/bazzite/pull/2155) (Apple Silicon / Fedora Asahi Remix support) was rebased onto `main` on 2026-12-09.
  - No actionable changes in the last 7 days in `aurora-silicon/m1n1`, `AsahiLinux/linux` (only kernel test robot build reports on `bits/270-thunderbolt` on `lore.kernel.org`), `AsahiLinux/m1n1`, `AsahiLinux/docs`, `AsahiLinux/asahi-installer`, `NVIDIA/open-gpu-kernel-modules#972`, or new upstream `lore.kernel.org` Apple USB4/Thunderbolt patch-series revisions.

## Critical eGPU precedent: non-standard ARM PCIe

Although NVIDIA is not a target of this project, the NVIDIA RTX 3090 work is an important architectural reference because it demonstrates that a discrete high-end PCIe GPU can operate on a non-standard Arm platform when platform and GPU-driver DMA assumptions are handled correctly.

- NVIDIA/open-gpu-kernel-modules#972 — Fixes for non-standard Arm SoC PCIe integrations
- aurora-silicon/linux#8 — M1 Thunderbolt/PCIe and recovery work

### Lessons from the NVIDIA precedent

The important lesson is not to copy NVIDIA code. It is to treat these as first-class validation points:

- DMA coherency must be detected rather than assumed.
- CPU/device cache maintenance must be correct.
- IOMMU translation must agree with GPU-visible addresses.
- ARM64 page-size/alignment assumptions can expose failures that are hidden on conventional systems.
- External PCIe links can have initialization and recovery behavior unlike internal PCIe.

## Apple Silicon transport

The Apple side is now the highest-priority dependency.

### Aurora Silicon

Aurora's Linux tree and m1n1 work are important because they cover Apple-specific PCIe, Thunderbolt/USB4, DART and recovery behavior. The organization continues active work on its Linux, m1n1 and U-Boot trees.

Track especially:

- Apple PCIe and external-I/O changes
- USB4/Thunderbolt NHI/router work
- DART/IOMMU and DMA changes
- PCIe tunnel recovery
- suspend/resume and parent/child ordering
- interrupt/device-tree changes
- M1/T8103/J313 support

### Asahi Linux

Asahi remains the primary upstream reference for Apple Silicon Linux hardware support.

Track:

- AsahiLinux/linux
- AsahiLinux/m1n1
- AsahiLinux/asahi-installer
- AsahiLinux/docs

For eGPU work, Linux and m1n1 are the highest-value sources. The docs/support matrix should be used to keep board-specific assumptions explicit.

### Apple USB4/Thunderbolt work

The September 2026 kernel series for M1/M2/M3 is especially relevant. It describes:

- ACIO as the parent block
- USB4 router hardware in ACIO
- NHI and DART within ACIO
- dynamic child-device population around the ACIO co-processor
- Apple-specific device-tree representation

This should be treated as a prerequisite branch of the project, not a detail to solve after the GPU is already attached.

## PCIe resource allocation and BARs

PCIe resource assignment is a distinct bring-up gate.

Linux has ongoing fixes for external PCIe GPUs where a bridge can receive an insufficient memory window for the GPU's BAR requirements. This means a GPU that enumerates correctly can still fail before amdgpu initialization because the PCI hierarchy cannot provide the required resources.

Project rule:

1. enumerate the hierarchy
2. inspect bridge windows
3. inspect endpoint BAR requirements
4. assign/reassign resources
5. only then debug amdgpu

Large BAR/ReBAR is not a prerequisite. First-light testing should prove that the GPU works with a resource layout the Apple/USB4 hierarchy can reliably provide.

## AMD external-GPU behavior

AMD is the first GPU target because upstream amdgpu already contains explicit external-device handling.

A recent amdgpu change disables runtime PM for externally attached dGPUs and notes that pci_is_thunderbolt_attached() does not cover all USB4 topologies. It instead accounts for removable-device state. This is directly relevant to Apple USB4 because Apple may not present the same bridge metadata as an Intel Thunderbolt hierarchy.

Track:

- external/removable classification
- runtime PM policy
- external VBIOS discovery
- switcheroo registration behavior
- GPU reset and PCIe error recovery
- large-BAR/resource behavior

The goal is to consume these behaviors, not replace them with an Apple-specific AMD driver.

## PCIe error handling and hotplug

External GPUs must be treated as removable PCIe devices.

Required tests include:

- link retraining
- transient PCIe completion failures
- AER reporting
- PCIe error recovery
- GPU reset/rebind
- surprise removal
- safe device teardown
- suspend/resume
- runtime PM

Linux Thunderbolt itself has explicit hotplug/tunnel handling, including queued hotplug work and external DP-resource management. Apple USB4 must eventually reach equivalent lifecycle behavior.

## Intel

No Apple Silicon + Intel Xe eGPU path is being treated as established yet.

Intel remains Phase 4 because the platform work should first prove that a generic external PCIe device and AMD GPU can survive the full lifecycle. Then compare xe/i915 requirements against the same transport, DART, DMA, reset and external-device layers.

## Downstream integration

### Omarchy Mac

Useful for practical Apple Silicon desktop integration and regression testing.

### Dakota / Bluefin Asahi

Useful for Fedora/Atomic kernel, Mesa and hardware-enable packaging.

### Bazzite

Bazzite is a downstream consumer, not the implementation location for Apple-specific PCIe/eGPU support. The standalone eGPU project should produce upstreamable kernel/platform work that can later be consumed by bazzite-asahi.

## NVIDIA references (diagnostic only)

NVIDIA remains explicitly out of scope. Its open driver and eGPU issue history is still useful for failure modes involving:

- non-coherent ARM64 DMA
- IOMMU/P2P address translation
- Thunderbolt/USB4 external-device detection
- ReBAR/BAR allocation
- surprise removal
- PCIe AER and completion timeouts
- external-GPU power management

Use these references to define tests and architecture, not as project dependencies.

## Monitoring rule

A watched repository becomes actionable for this project when it contains a meaningful change involving:

- USB4 or Thunderbolt
- PCIe host/endpoint support
- DART/IOMMU
- DMA coherency or cache maintenance
- MSI/MSI-X or interrupt routing
- BAR/resource handling
- PCIe reset or AER
- hotplug or surprise removal
- PCIe tunnel recovery
- power management
- device-tree descriptions of relevant hardware
- AMD or Intel GPU enablement on Apple Silicon
- Fedora/Atomic packaging required to consume those changes

Routine desktop changes are not eGPU progress unless they affect one of these layers.

## Primary references

- Aurora Silicon Linux: https://github.com/aurora-silicon/linux
- Aurora Silicon m1n1: https://github.com/aurora-silicon/m1n1
- Aurora Silicon U-Boot: https://github.com/aurora-silicon/u-boot
- Asahi Linux kernel: https://github.com/AsahiLinux/linux
- Asahi m1n1: https://github.com/AsahiLinux/m1n1
- Asahi docs: https://github.com/AsahiLinux/docs
- Bazzite: https://github.com/ublue-os/bazzite
