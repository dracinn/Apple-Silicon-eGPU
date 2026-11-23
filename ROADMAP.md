# Roadmap

## Phase 0 — Apple platform research

- [ ] Map M1/T8103 USB-C, USB4/Thunderbolt and PCIe topology
- [ ] Track Apple USB4/Thunderbolt host-controller work
- [ ] Identify existing Asahi/Aurora PCIe and DART/IOMMU support
- [ ] Build a hardware, enclosure, cable, firmware, kernel and Mesa test matrix
- [ ] Define minimum kernel/configuration requirements
- [ ] Reproduce the known Apple PCIe/tunnel recovery path before GPU testing

> 2026-11-23 note: Asahi now lists M1/M2 *Thunderbolt (Base)* as `linux-asahi`, but *Thunderbolt PCIe Adaptor* is still WIP. The Phase 1 transport items stay blocked on the PCIe adaptor, not on the router/NHI. Aurora gave the M1 USB4 NHI and PCIe-C DARTs their power domains (fixes an SError when a DART probes with its block off), so test kernels should include it. See RESEARCH.md, 2026-11-23 weekly watch.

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
