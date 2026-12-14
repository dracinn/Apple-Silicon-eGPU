# Roadmap

## Phase 0 — Apple platform research

- [ ] Map M1/T8103 USB-C, USB4/Thunderbolt and PCIe topology
- [ ] Track Apple USB4/Thunderbolt host-controller work
- [ ] Identify existing Asahi/Aurora PCIe and DART/IOMMU support
- [ ] Build a hardware, enclosure, cable, firmware, kernel and Mesa test matrix
- [ ] Define minimum kernel/configuration requirements
- [ ] Reproduce the known Apple PCIe/tunnel recovery path before GPU testing

## Phase 1 — PCIe transport and resources

- [ ] Detect and initialize Apple USB4/Thunderbolt infrastructure
- [ ] Establish a recoverable PCIe tunnel
- [ ] Enumerate a simple non-GPU PCIe endpoint
- [ ] Verify PCIe configuration-space access
- [ ] Verify PCI bridge hierarchy and upstream windows
- [ ] Verify endpoint BAR assignment
- [ ] Verify resource reassignment when BARs do not fit initially *(2026-12-14 upstream note: [aurora-silicon/linux#4249](https://github.com/aurora-silicon/linux/pull/4249) proposes `pci=noiovbars` so SR-IOV VF BARs do not exhaust bounded Apple tunnel bridge windows; [#3592](https://github.com/aurora-silicon/linux/pull/3592) tracks raising the 128-byte tunnel MPS default.)*
- [ ] Verify MSI/MSI-X interrupts
- [ ] Verify PCIe AER reporting and recovery

**Gate:** a generic PCIe endpoint must remain usable through enumeration, resource assignment, interrupt delivery and link recovery before attaching a GPU.

## Phase 2 — DART, DMA and device lifecycle

- [ ] Validate Apple DART/IOMMU mappings *(2026-12-14 upstream note: `aurora-silicon/linux` merged fail-closed DART TLB retirement [#3310](https://github.com/aurora-silicon/linux/pull/3310), stream-map/high-SID validation [#5885](https://github.com/aurora-silicon/linux/pull/5885), shutdown DART gating [#5594](https://github.com/aurora-silicon/linux/pull/5594), and full 42-bit `T6040` PCIe-C IOVA windows [#4251](https://github.com/aurora-silicon/linux/pull/4251).)*
- [ ] Determine actual PCIe DMA coherency behavior on M1/T8103
- [ ] Validate CPU/device cache maintenance and DMA synchronization
- [ ] Test DMA across representative buffer sizes and alignments
- [ ] Test device reset
- [ ] Test PCIe link retraining/recovery
- [ ] Test Thunderbolt/USB4 hotplug
- [ ] Test surprise removal safely
- [ ] Test suspend/resume and parent/child ordering *(2026-12-14 upstream note: `aurora-silicon/linux` merged native CIO sleep for s2idle with active PCIe tunnels [#5332](https://github.com/aurora-silicon/linux/pull/5332), `tb->lock` deadlock fix [#5411](https://github.com/aurora-silicon/linux/pull/5411), and shutdown/reboot quiescing [#5927](https://github.com/aurora-silicon/linux/pull/5927)/[#5921](https://github.com/aurora-silicon/linux/pull/5921); open [#3962](https://github.com/aurora-silicon/linux/pull/3962) fixes a post-sleep unplug DART clock-protection hang.)*
- [ ] Document failure modes and required instrumentation

**Gate:** a generic endpoint must complete DMA and reset/recovery tests without silent corruption or IOMMU faults.

## Phase 3 — AMD eGPU

- [ ] Enumerate a supported AMD GPU
- [ ] Confirm PCI bridge windows and all required GPU BARs
- [ ] Bind upstream amdgpu without Apple-specific GPU-driver changes where possible *(2026-12-14 upstream note: open [aurora-silicon/linux#4068](https://github.com/aurora-silicon/linux/pull/4068) addresses an `amdgpu` dumb-buffer `SIGBUS` behind non-posted VRAM BARs (`IORESOURCE_MEM_NONPOSTED`) observed with an RX 7900 XTX over Thunderbolt on J413.)*
- [ ] Validate external/removable-device classification *(2026-12-14 upstream note: open [aurora-silicon/linux#2992](https://github.com/aurora-silicon/linux/pull/2992) marks PCI devices below DT `external-facing` ports as untrusted and removable on arm64 without ACPI.)*
- [ ] Validate VBIOS discovery path for an external GPU
- [ ] Validate VRAM/GART and DMA
- [ ] Validate command submission
- [ ] Validate GPU reset/error recovery
- [ ] Validate Mesa Vulkan
- [ ] Validate OpenGL
- [ ] Test GPU offload
- [ ] Test external display through the eGPU
- [ ] Test runtime PM policy for externally attached GPUs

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
