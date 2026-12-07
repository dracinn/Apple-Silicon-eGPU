# Roadmap

## Phase 0 — Apple platform research

- [ ] Map M1/T8103 USB-C, USB4/Thunderbolt and PCIe topology
- [ ] Track Apple USB4/Thunderbolt host-controller work
- [ ] Identify existing Asahi/Aurora PCIe and DART/IOMMU support
- [ ] Build a hardware, enclosure, cable, firmware, kernel and Mesa test matrix
- [ ] Define minimum kernel/configuration requirements
- [ ] Reproduce the known Apple PCIe/tunnel recovery path before GPU testing

> 2026-11-23 note: Asahi now lists M1/M2 *Thunderbolt (Base)* as `linux-asahi`, but *Thunderbolt PCIe Adaptor* is still WIP. The Phase 1 transport items stay blocked on the PCIe adaptor, not on the router/NHI. Aurora gave the M1 USB4 NHI and PCIe-C DARTs their power domains (fixes an SError when a DART probes with its block off), so test kernels should include it. See RESEARCH.md, 2026-11-23 weekly watch.

> 2026-11-30 note: M1 test kernels must also include Aurora's T8103 ACIO fixes. These are the retimer-scan skip and sideband-idle wait (without them, hotplug can crash the ACIO firmware), the router-sleep-before-power-off rule (removing CIO power with the router active resets the SoC), and ATC PHY restore after deep sleep. A J313 + ASM2464 USB4 NVMe enclosure was reported working across hotplug and S2R. That is a reference result, not this project's own hardware run. See RESEARCH.md, 2026-11-30 weekly watch.

## Phase 1 — PCIe transport and resources

- [ ] Detect and initialize Apple USB4/Thunderbolt infrastructure
- [ ] Establish a recoverable PCIe tunnel
- [ ] Enumerate a simple non-GPU PCIe endpoint
- [ ] Verify PCIe configuration-space access
- [ ] Verify PCI bridge hierarchy and upstream windows
- [ ] Verify endpoint BAR assignment
- [ ] Verify resource reassignment when BARs do not fit initially
- [ ] Verify MSI/MSI-X interrupts
- [ ] Verify PCIe AER reporting and recovery

> 2026-11-23 note: add a check to the bridge-window/BAR items. The Apple port block has its own prefetchable-window enable (`PORT_PREFMEM_ENABLE`, `0x994`). If it is not written, BARs behind the root port's prefetchable window read all-ones with no AER, even when the PCI bridge windows are correct (aurora-silicon/linux#2154, T600x/T602x; T8103 `kernel_init` already writes it). Record this register when debugging all-ones BAR reads. For MSI after resume, also check that the port's MSI doorbell routing is restored (Aurora `PCI: apple-msi` replay on T8142).

> 2026-11-30 note: for the resource and interrupt items, also record root-port and endpoint MPS/MRRS (Apple tunnel ports reset to 128 B; aurora-silicon/linux#3592) and the PCIe-C DART's IOVA width from the ADT. On T8112/T600x the DART is 32-bit, and the MSI doorbell page (`0xfffff000`) must be outside the tunnel IOVA space, or endpoint DMA writes arrive as MSIs (aurora-silicon/linux#3625). On adopted hosts, check that bus numbers match the bootloader's RID→SID map.

> 2026-12-07 note: the MSI doorbell-page clamp also covers M1 (T8103) tunnel DARTs ([aurora-silicon/linux#3625](https://github.com/aurora-silicon/linux/pull/3625), merged). On T600x the 32-bit profile now comes from DT `apple,dma-range` ([aurora-silicon/linux#4461](https://github.com/aurora-silicon/linux/pull/4461)). For re-enumeration tests, use the global `/sys/bus/pci/rescan`, because per-device and per-bus rescans return `-EOPNOTSUPP` on reset-sensitive Apple host bridges ([aurora-silicon/linux#4569](https://github.com/aurora-silicon/linux/pull/4569)). On M1, Aurora no longer binds tunneled PCIe-C PIODMA ([aurora-silicon/linux#3845](https://github.com/aurora-silicon/linux/pull/3845)), and idle ATC PCIe domains now power off ([aurora-silicon/linux#3223](https://github.com/aurora-silicon/linux/pull/3223)). Record the domain state when debugging tunnel bring-up.

**Gate:** a generic PCIe endpoint must remain usable through enumeration, resource assignment, interrupt delivery and link recovery before attaching a GPU.

## Phase 2 — DART, DMA and device lifecycle

- [ ] Validate Apple DART/IOMMU mappings
- [ ] Determine actual PCIe DMA coherency behavior on M1/T8103
- [ ] Validate CPU/device cache maintenance and DMA synchronization
- [ ] Test DMA across representative buffer sizes and alignments
- [ ] Test device reset
- [ ] Test PCIe link retraining/recovery
- [ ] Test Thunderbolt/USB4 hotplug
- [ ] Test surprise removal safely
- [ ] Test suspend/resume and parent/child ordering
- [ ] Document failure modes and required instrumentation

> 2026-11-23 note: the Aurora T6050 router sleep-in-place series gives a reference order for suspend with a tunnel up: PCIe port `PME_Turn_Off` to L2, then save the DART, then the routers sleep, and a tunnel that is gone after wake is closed as an unplug. Add DART map/unmap cost to the instrumentation list: on M1, Thunderbolt networking RX is DART-bound at about 9 Gbps (AsahiLinux/linux#678).

> 2026-11-30 note: on M1, firmware sleep powers off the whole PCIe complex. The ports' MSI setup and RID→SID map must be restored, and functions must be put back in D0 before their state is restored. The suspend/resume item should check both. Devices behind a DT `external-facing` port are currently *not* marked untrusted or removable (the fix was reverted, aurora-silicon/linux#2992). Run the DMA size/alignment tests with and without it, because it changes strict-domain and swiotlb bouncing behavior on 16 KiB pages.

> 2026-12-07 note: add three lifecycle cases. (1) Unplug after a docked sleep: a J713 hung on DART clock protection ([aurora-silicon/linux#3962](https://github.com/aurora-silicon/linux/pull/3962), open), and a router leaving during CIO wake used to panic ([aurora-silicon/linux#3960](https://github.com/aurora-silicon/linux/pull/3960), open). (2) Reboot and power-off with an eGPU attached: these hung or panicked on M5 Pro ([aurora-silicon/linux#4767](https://github.com/aurora-silicon/linux/issues/4767)). (3) Firmware link recovery: it can leave the USB4 link in "Dead End" until replug ([aurora-silicon/linux#4725](https://github.com/aurora-silicon/linux/issues/4725)). DART unmap now fails closed if TLB retirement fails ([aurora-silicon/linux#3310](https://github.com/aurora-silicon/linux/pull/3310)), so log a panic from that path as a DART bug, not a GPU bug.

**Gate:** a generic endpoint must complete DMA and reset/recovery tests without silent corruption or IOMMU faults.

## Phase 3 — AMD eGPU

- [ ] Enumerate a supported AMD GPU
- [ ] Confirm PCI bridge windows and all required GPU BARs
- [ ] Bind upstream amdgpu without Apple-specific GPU-driver changes where possible
- [ ] Validate external/removable-device classification
- [ ] Validate VBIOS discovery path for an external GPU
- [ ] Validate VRAM/GART and DMA
- [ ] Validate command submission
- [ ] Validate GPU reset/error recovery
- [ ] Validate Mesa Vulkan
- [ ] Validate OpenGL
- [ ] Test GPU offload
- [ ] Test external display through the eGPU
- [ ] Test runtime PM policy for externally attached GPUs

> 2026-11-30 note: "Bind upstream amdgpu without Apple-specific GPU-driver changes" needs refining. Apple PCIe BARs are non-posted (`IORESOURCE_MEM_NONPOSTED`), so amdgpu and radeon need generic arm64 non-posted-BAR fixes: BO I/O helpers instead of plain `memset()`/`memcpy()` on VRAM BOs, no `dc zva`, and `ioremap_np()` for ROM, SMU and BAR0. They also need a 16 KiB-page fix in `amdgpu_vm_update_range()`. These are not Apple-specific, but they are not in mainline. Aurora reports an R9 390X (M5 Pro, merged #3466/#3464) and an RX 7900 XTX (M2 Air, open #3625) initializing and rendering. External/removable classification is still unresolved on DT systems, and amdgpu s2idle resume failed on 2 of 3 cycles. These are reference results only; no checkbox changes.

> 2026-12-07 note: the amdgpu/radeon non-posted-BAR fixes and [aurora-silicon/linux#3625](https://github.com/aurora-silicon/linux/pull/3625) are now merged in Aurora `main`, but are still not in mainline. [aurora-silicon/linux#3894](https://github.com/aurora-silicon/linux/pull/3894) lets BAR0 grow behind Apple TB switches by releasing empty hotplug-port windows, up to the host's 64-bit aperture (1 GiB BAR0 on T8112, 4 GiB on 8 GiB apertures). Ilpo Järvinen's resource-release series changes the same rollback path upstream. ReBAR stays a compatibility dimension, not a first-light requirement. For RDNA4 runtime-PM tests, record whether the gfx v12 switch-port D3 quirk ([series 1234053](https://patchwork.kernel.org/project/linux-pci/list/?series=1234053)) is applied. No checkbox changes.

**Important:** large BAR/ReBAR is an optimization/compatibility dimension, not a prerequisite for first light. First prove stable operation with the resource layout the platform can actually provide.

## Phase 4 — Intel eGPU

- [ ] Determine supported Intel GPU generations
- [ ] Test xe where applicable
- [ ] Test i915 where required
- [ ] Validate Intel external-device lifecycle behavior
- [ ] Validate Mesa ANV/Iris
- [ ] Test GPU offload
- [ ] Test external display
- [ ] Compare Intel-specific reset, DMA and power-management requirements with AMD

> 2026-11-23 note: an Intel Arc Pro B60 behind an M1 Max USB4 tunnel had readable BAR0/VRAM after the prefetchable-window fix (aurora-silicon/linux#2154). This is BAR-access evidence only. xe binding, DMA and display are untested, and Phase 4 still follows the Phase 1–3 gates.

> 2026-11-30 note: aurora-silicon/linux#3520 (open, compile-only) makes `drm/xe` build and target arm64 16 KiB pages and non-posted LMEM BARs. i915 stays x86-only upstream, so "Test i915 where required" is not applicable on Apple Silicon unless that changes.

> 2026-12-07 note: [aurora-silicon/linux#3520](https://github.com/aurora-silicon/linux/pull/3520) is merged, but it has still only been host-tested, with no Arc hardware.

## Phase 5 — Integration and upstreaming

- [ ] Hotplug reliability
- [ ] Surprise-removal handling
- [ ] Runtime power management
- [ ] Suspend/resume
- [ ] External displays
- [ ] Multi-GPU scheduling/offload
- [ ] Fedora Asahi compatibility
- [ ] Aurora compatibility
- [ ] Omarchy / Dakota / Bluefin Asahi compatibility
- [ ] Bazzite compatibility
- [ ] Upstream applicable Apple kernel changes
- [ ] Document a reproducible developer/test setup

## Out of scope

- NVIDIA as a supported target
- macOS
- A replacement GPU driver stack
- Reimplementing standard Linux PCIe, amdgpu, xe/i915, or Mesa functionality
