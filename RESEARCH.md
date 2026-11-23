# Research Sources

This project uses the Apple Silicon Linux repositories already being watched for the broader M-series Linux development work as upstream research sources. They are reference material for architecture, device bring-up, kernel changes, boot/runtime behavior, and downstream integration.

## Current upstream picture

As of October 2026, Apple M1 PCIe and DART support are established Linux platform capabilities, while Apple USB4/Thunderbolt support remains active development work. Asahi's M1 support matrix lists PCIe from Linux 5.16 and DART from 5.15, while Thunderbolt and DP Alt Mode remain WIP. Aurora's current M1 notes likewise describe PCIe host support as configured while USB4/Thunderbolt remains driver/development work.

A September 2026 kernel series adds initial USB4/Thunderbolt support for Apple M1/M2/M3 SoCs. It describes Apple ACIO as containing the USB4 router, NHI and DART, with those functions dynamically populated around the ACIO co-processor. This is a major dependency for an Apple Silicon eGPU path because the external PCIe transport cannot be treated as a conventional PC Thunderbolt root complex.

### 2026-11-23 weekly watch (2026-11-16 → 2026-11-23)

**Support status**

- Asahi docs now split "Thunderbolt" on M1/M1 Pro/Max/Ultra and M2/M2 Pro/Max/Ultra into *Thunderbolt (Base)* = `linux-asahi`, *Thunderbolt PCIe Adaptor* = WIP and *Thunderbolt DP Adaptor* = WIP ([AsahiLinux/docs@0cd7d0b](https://github.com/AsahiLinux/docs/commit/0cd7d0b29a), [@a1ff031](https://github.com/AsahiLinux/docs/commit/a1ff0317e5)). The USB4 router/NHI base is downstream-available; the PCIe tunnel adaptor that an eGPU needs is still WIP in Asahi.
- Sven Peter's "Initial USB4/Thunderbolt support for Apple M1/M2/M3 SoCs" series: no new revision this week (latest is still [v2, 2026-09-06](https://patchwork.kernel.org/series/1159177/)).

**BAR/resources (eGPU-relevant precedent)**

- [aurora-silicon/linux#2154](https://github.com/aurora-silicon/linux/pull/2154) (open): on T600x/T602x tunnel ports (`tunnel_cold_init`), `PORT_PREFMEM_ENABLE` (port reg `0x994`) was never written, so every CPU read of a BAR behind the root port's prefetchable window returned all-ones with no AER. Found on a 16" M1 Max with an **Intel Arc Pro B60 in a Sonnet Breakaway Box over USB4**; one write to the register made BAR0 and VRAM readable. On T8103 with `apple,pciec-kernel-init` the existing `kernel_init` hook already writes it. This is the first public report of a discrete GPU's BARs being reachable over an Apple USB4 PCIe tunnel, and it confirms that a correct bridge window is not enough: the Apple port block has its own prefetchable-window enable.
- Upstream PCI: Ilpo Järvinen, "PCI: Serialize bridge window sizing and resource assignment" [v1](https://patchwork.kernel.org/series/1212933/) / [v2](https://patchwork.kernel.org/series/1217402/) (2026-11-20). It closes races between hotplug/rescan sizing and BAR resize (including a bridge window programmed over RAM) and prepares a follow-up that sizes already-assigned bridge windows properly. This affects hotplugged eGPU resource assignment and later ReBAR.

**DART/IOMMU and device tree (M1)**

- [aurora-silicon/linux@2830de2](https://github.com/aurora-silicon/linux/commit/2830de22ef4a): t8103/t8112/t600x/t602x USB4 NHI DARTs (`usb4_N_dart`) and PCIe-C tunnel DARTs (`apciecN_dart`) now name their engine's power domain (`ps_atcN_cio` / `ps_atcN_pcie`). Before this, a DART could probe with its block off and SError on the first register read. On non-Ultra M1/M2 `ATCn_PCIE` is always-on, so the PCIe-C DARTs now take the DART driver's retained-domain path (no save on suspend, no reset on resume). A new lint, [scripts/dtc apple-dart-pd-check](https://github.com/aurora-silicon/linux/commit/6539f980c1ec), enforces it.
- [AsahiLinux/linux#678](https://github.com/AsahiLinux/linux/issues/678) (open): on M1 Mac mini, Thunderbolt networking RX is capped at about 9 Gbps (vs 27 Gbps TX) by per-packet DART map/unmap and `apple_dart_domain_flush_tlb` in `tbnet_poll()`. This is the first public measurement of DART mapping cost on an Apple USB4 DMA path. GPU DMA mostly uses long-lived mappings, but streaming paths should be profiled for the same cost.
- [aurora-silicon/u-boot#62](https://github.com/aurora-silicon/u-boot/issues/62) (open): U-Boot's `apple_dart` TLB flush spins forever on BUSY (Linux bounds it at 100 µs). [aurora-silicon/u-boot#65](https://github.com/aurora-silicon/u-boot/pull/65) (open) stops U-Boot from bringing up PCIe unless USB is started at boot, since the OS resets every port anyway.

**Tunnel lifecycle, power management, MSI**

- Aurora T6050 (M5) USB4 router sleep-in-place series: the tunnelled PCIe port is taken down with `PME_Turn_Off` to L2 before the routers sleep, and its DART is saved. A tunnel that disappears with its dock across sleep is closed as an unplug, and its functions return with the dock ([@49de17d](https://github.com/aurora-silicon/linux/commit/49de17df86f5), [@28b371b](https://github.com/aurora-silicon/linux/commit/28b371b9fab6), [@4753de8](https://github.com/aurora-silicon/linux/commit/4753de83251a), [@5a72f37](https://github.com/aurora-silicon/linux/commit/5a72f3765353)). This is the first Apple-specific reference for the parent/child order across suspend with a PCIe tunnel up (Phase 2).
- [aurora-silicon/linux#2692](https://github.com/aurora-silicon/linux/pull/2692) (merged): native CIO deep sleep on the M4 MacBook Air no longer refuses a partner with no PCIe tunnel. T6050 still refuses a sleep with no tunnel.
- [aurora-silicon/linux@5f983e2](https://github.com/aurora-silicon/linux/commit/5f983e28d869): `PCI: apple-msi` replays port MSI doorbell routing at noirq resume, because a T8142 platform wake resets it while the PCI core restores only the endpoint MSI capability. This is a candidate failure mode for tunnelled-endpoint MSI after resume.
- [aurora-silicon/linux#2405](https://github.com/aurora-silicon/linux/pull/2405) / [#2326](https://github.com/aurora-silicon/linux/issues/2326) (open): the ACIO start retries the CIO reset deassert because it times out on resume with a USB4 tunnel up. The root cause is unknown.
- [aurora-silicon/linux#2257](https://github.com/aurora-silicon/linux/pull/2257) (open): Thunderbolt PCIe tunnels on every M1/M2 Ultra port. ATC tunnel-clock and DART tunnel paths are now selected by IP compatible (`apple,t8103-atcphy` and others) instead of by machine.
- AsahiLinux/linux `bits/170-atc`: the ATC PHY gained a USB4 pipehandler state and initial M3/T8122 Thunderbolt support ([ce5caa7](https://github.com/AsahiLinux/linux/commit/ce5caa745f52), [13c3e8e](https://github.com/AsahiLinux/linux/commit/13c3e8e5188b)). The upstream counterpart is "phy: apple: atc: Add M3 support" [v2](https://patchwork.kernel.org/series/1218609/).

**Upstream Thunderbolt core**

- "thunderbolt: Add support platform NHI driver" [v3](https://patchwork.kernel.org/series/1219533/) (MediaTek, 2026-11-23): drops `CONFIG_USB4`'s hard `depends on PCI`, splits PCIe NHI and ICM into an opt-in `thunderbolt_pci.ko`, and adds an MMIO platform NHI with runtime PM. The binding is ACPI-only, but this is the core refactor that a non-PCI Apple ACIO NHI also needs. It also lengthens the lane-adapter link-up timeout and drops a `WARN_ON()` in `tb_disconnect_pci()`.
- "thunderbolt: cancel the queued control requests on teardown" [RFC v3](https://patchwork.kernel.org/series/1216887/): fixes a use-after-free of the control channel in `tb_domain_remove()` that is relevant to surprise removal and NHI teardown.

**Not actionable this week:** NVIDIA/open-gpu-kernel-modules#972 and aurora-silicon/linux#8 had no activity. AsahiLinux/m1n1 and aurora-silicon/m1n1 had only alias, firmware-version and hypervisor changes. AsahiLinux/asahi-installer and ublue-os/bazzite had nothing eGPU-relevant (Bazzite moved to kernel 7.3.4-ogc10).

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

As of 2026-11-23 the only public data point is [aurora-silicon/linux#2154](https://github.com/aurora-silicon/linux/pull/2154): an Intel Arc Pro B60 behind an M1 Max USB4 tunnel had readable BAR0/VRAM once the Apple root port's prefetchable-window enable was written. That shows BAR reachability only. It does not show xe binding, DMA or display.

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
