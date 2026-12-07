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

### 2026-11-30 weekly watch (2026-11-23 → 2026-11-30)

**AMD eGPU first light on Apple Silicon (Phase 3 precedent)**

- [aurora-silicon/linux#3625](https://github.com/aurora-silicon/linux/pull/3625) (open), "first M2 eGPU": an **RX 7900 XTX** in a JHL9480 TB5 enclosure binds and renders on a J413 (M2 Air, T8112). amdgpu brings up PSP, SMU, DMUB and all rings with no AER. radeonsi readback is exact, RADV vkmark works, and amdgpu unbind/rebind across Thunderbolt deauthorize/reauthorize passes 3/3. It needed three platform fixes:
  - The T8112 and T600x PCIe-C DARTs use a 32-bit profile. The ADT gives vm-base 0 and vm-size 4 GiB, but the driver had programmed them as 42-bit, so every upstream DMA read was Completer-Aborted with **no DART fault**.
  - The MSI doorbell page (`0xfffff000`) is kept out of the tunnel IOVA space. When the allocator handed it to the GPU, GPU DMA writes were taken as millions of MSIs and the fence interrupts were lost.
  - Each tunnel gets an `apple,dma-range`, and the tunnel power domain is held in s2idle (`s2idle_hold_domain`). Without the hold the GPU came back in D3cold.
  - Still failing: amdgpu resumed cleanly on 1 of 3 s2idle cycles (the non-ACPI "S3 suspend aborted → MODE1 reset → device lost" path). SDMA GTT↔VRAM runs at only 5–6 Gb/s. Untested: deep S2R, a monitor on the eGPU, and physical unplug.
- [aurora-silicon/linux#3466](https://github.com/aurora-silicon/linux/pull/3466) (merged) and [#3464](https://github.com/aurora-silicon/linux/pull/3464) (merged): an **R9 390X (Hawaii)** over TB5 on an M5 Pro (T6050) now initializes under both amdgpu (CIK) and radeon, and RADV plus radeonsi run on stock Fedora Mesa 26.2.7.
  - Root cause: Apple PCIe BARs are `IORESOURCE_MEM_NONPOSTED`, so VRAM BOs are mapped Device-nGnRnE. Plain `memset()`/`memcpy()` and compiler-merged stores into them take alignment faults, and `memset(0)` emits `dc zva`, which the fabric answers with an asynchronous SError.
  - amdgpu ReBAR asked for an 8 GB BAR0, which did not fit in the tunnel's 8 GB window, and fell back to 256 MB. This supports the "ReBAR is not a first-light prerequisite" rule.
- Follow-ups (open): [#3487](https://github.com/aurora-silicon/linux/pull/3487) covers the remaining amdgpu VRAM-BO paths (GFX6–12, SDMA, VCN, PowerPlay). [#3518](https://github.com/aurora-silicon/linux/pull/3518) covers non-posted ROM, SMU and BAR0 mappings, including `pci_map_rom()`, and fixes a **16 KiB host-page sub-page bug in `amdgpu_vm_update_range()`**. [#3486](https://github.com/aurora-silicon/linux/pull/3486) adds PCI core handling: no `resourceN_wc`, and uncached BAR mmaps on non-posted BARs. These came from the November "USB4 eGPU non-posted BAR support for amdgpu/TTM" sync ([#766](https://github.com/aurora-silicon/linux/pull/766)).

**Intel (Phase 4 precedent)**

- [aurora-silicon/linux#3520](https://github.com/aurora-silicon/linux/pull/3520) (open) builds `drm/xe` on arm64 16 KiB kernels.
  - It drops the `PAGE_SIZE_4KB` Kconfig dependency, fixes `PAGE_SIZE`/`PAGE_SHIFT` misuse in the GuC, ring, migrate and BO code, and routes LMEM through `ioremap_np()`, uncached TTM and fault-time migration.
  - It is compile- and host-test-only; there is no Arc card in that lab. Together with the Arc Pro B60 BAR-read result from last week, this is the first concrete list of xe changes for Apple Silicon.

**PCIe resources, MPS, DMA trust**

- [aurora-silicon/linux#2154](https://github.com/aurora-silicon/linux/pull/2154) merged as [@1102ece](https://github.com/aurora-silicon/linux/commit/1102ece017fd) (`PORT_PREFMEM_ENABLE` on cold-initialized tunnel ports).
- [aurora-silicon/linux#3592](https://github.com/aurora-silicon/linux/pull/3592) (open): Apple tunnel root ports come out of reset at 128-byte MPS, and the whole tunnel hierarchy inherits it. A per-host-bridge `mps_performance` policy (MRRS clamped to MPS) raised RX 7900 XTX SDMA from about 48/50 to 52/55 Gb/s on a K114s. The `safe` policy gives no gain because every TB enclosure has hot-plug bridges.
- [@b30c01c](https://github.com/aurora-silicon/linux/commit/b30c01cad847) / [@0c355d5](https://github.com/aurora-silicon/linux/commit/0c355d539c7f): `pci_host_bridge.no_reassign_bus` keeps bootloader bus numbers on adopted Apple hosts. The bootloader's `iommu-map` names endpoints by RID, so renumbering breaks RID→SID routing.
- [@027c947](https://github.com/aurora-silicon/linux/commit/027c9476464d), reverted by [@4522dde](https://github.com/aurora-silicon/linux/commit/4522dde38ec2); still open as [#2992](https://github.com/aurora-silicon/linux/pull/2992):
  - On DT systems, devices below an `external-facing` port are no longer marked untrusted or removable, because `arch_pci_dev_is_removable()` is ACPI-only.
  - So Apple-tunnelled devices get no strict DMA domain, no swiotlb bouncing of sub-16 KiB buffers, and ATS stays allowed. The same gap affects amdgpu's external/removable classification.
  - The fix was reverted until dock NVMe/NIC throughput is measured on one Mac per USB4 generation.
- Upstream [PCI: Serialize bridge window sizing and resource assignment v3](https://patchwork.kernel.org/series/1222664/) (2026-11-25). Upstream [PCI: apple: Release port IRQs and domains on driver detach](https://patchwork.kernel.org/series/1223095/) (2026-11-26). Upstream [iommu/apple-dart: Properly check the error v2](https://patchwork.kernel.org/series/1226634/) (2026-11-30): an ERR_PTR from `pci_device_group()` was dereferenced.

**M1 (T8103/J313) transport and lifecycle**

- [@0a0a2ac](https://github.com/aurora-silicon/linux/commit/0a0a2ac1fd1a) and [@05a43e1](https://github.com/aurora-silicon/linux/commit/05a43e16a006) fix an ACIO firmware crash on hotplug on M1.
  - The crash: `tb_retimer_scan()` probed a non-existent retimer and then wrote `PORT_CS_1` while PND was still set. The ACIO co-processor panicked (`assert_id=1313`) and the host router died.
  - The fix skips retimer scans on Apple NHIs (`QUIRK_NO_RETIMER_SCAN`) and waits for sideband idle before writing.
  - Tested on a **J313 with an ASM2464 USB4 NVMe enclosure (40 Gbps, 2.8 GB/s)** across cold boot, hot-unplug/replug and S2R. This is a public generic-PCIe-endpoint-over-USB4 result on the exact target board.
- M1 suspend-to-RAM landed: [@e8f3f34](https://github.com/aurora-silicon/linux/commit/e8f3f34255) adds the sleep driver and [@8cc14f3](https://github.com/aurora-silicon/linux/commit/8cc14f33ff65) enables it on J313.
  - [@c1166e0](https://github.com/aurora-silicon/linux/commit/c1166e01a559): firmware sleep removes power from the whole PCIe complex, and the ports' clocks, interrupt masks, **MSI setup and RID→SID map** are lost. They are now saved and restored.
  - [@fba4ec5](https://github.com/aurora-silicon/linux/commit/fba4ec5680bf): a function is put back in D0 before its state is restored. Without it, MSI re-enable fails with -EINVAL.
- T8103 ACIO deep-sleep teardown: [@834e5de](https://github.com/aurora-silicon/linux/commit/834e5defedc6), [@bbd2152](https://github.com/aurora-silicon/linux/commit/bbd215282cce), [@ff817bf](https://github.com/aurora-silicon/linux/commit/ff817bf9845c), [@dbb7b44](https://github.com/aurora-silicon/linux/commit/dbb7b44b3d99).
  - Removing power from `ps_atc*_cio` while router firmware is active **resets the SoC**. The router must enter ACIO sleep first, and a failed sleep now keeps the domain up.
  - The ATC PHY and dummy-PIPE state must be restored after deep sleep. Otherwise restarting the router resets the SoC.
  - [@e1924d0](https://github.com/aurora-silicon/linux/commit/e1924d043f38) allows PCIe-C DART tunnel state save/restore with the M1's non-locking tunables.
- [@46ca1b6](https://github.com/aurora-silicon/linux/commit/46ca1b6a5718) refills the link-lost restart budget after a rebuilt domain. Open [#1245](https://github.com/aurora-silicon/linux/pull/1245) adds a slow 120 s retry for a port whose peer stays away.
- [@3e72a0c](https://github.com/aurora-silicon/linux/commit/3e72a0ce5a9b): `igc` behind a tunnelled PCIe-C port can be removed in order before deep sleep (CalDigit TS5 dock). This is a reference for orderly endpoint teardown.
- DT: [@857b0ab](https://github.com/aurora-silicon/linux/commit/857b0abe13f3) wires the T8103 USB4 DP-IN AIC interrupts; before, the NHI fell back to 20 ms polling. [@a90a2bf](https://github.com/aurora-silicon/linux/commit/a90a2bfab82d) enables CLKREQ/L1SS on J313 port00. Open [#3551](https://github.com/aurora-silicon/linux/pull/3551) moves the T8103 PCIe-C tunnel PIODMA engines under the tunnel nodes.
- [AsahiLinux/m1n1#771](https://github.com/AsahiLinux/m1n1/pull/771) (merged, [5d915ba](https://github.com/AsahiLinux/m1n1/commit/5d915bad07)): ACIO/NHI tunables and `thunderbolt-drom` are now copied by ADT/FDT MMIO address matching, not DT aliases. Test setups need m1n1 and kernel DTs that agree on node addresses.

**Upstream Thunderbolt core**

- [thunderbolt + atlantic: preserve dock across s2idle; fix surprise-removed deadlock](https://patchwork.kernel.org/series/1222107/) (v1, 2026-11-25): an opt-in `thunderbolt.s2idle_preserve`. It also fixes an atlantic deadlock when a dock is unplugged during sleep, which is a surprise-removal precedent.
- [Qualcomm USB4 host router](https://patchwork.kernel.org/series/1221267/) (RFC, 2026-11-24): a second non-PCI, DT-based USB4 host. It carries generic NHI changes (non-MSI-X ring IRQs, a `pre_switch_suspend` hook, `TB_TIMEOUT` 500 ms) and joins the still-forming USB4 DT-binding discussion that Apple ACIO also depends on.
- [phy: apple: atc: Add M3 support v3](https://patchwork.kernel.org/series/1222158/) (2026-11-25).
- Sven Peter's Apple USB4 series still has no new revision ([v2, 2026-09-06](https://patchwork.kernel.org/series/1159177/)).

**Not actionable this week:** NVIDIA/open-gpu-kernel-modules#972 (no activity since 2026-10-03). aurora-silicon/linux#8 (closed 2026-10-08). aurora-silicon/m1n1 (agent and CI policy only). aurora-silicon/u-boot (boot, MTP and CI only; #62 and #65 are unchanged from last week). AsahiLinux/docs (keyboard layout). AsahiLinux/asahi-installer (Python bump). AsahiLinux/linux (display, audio and Type-C only). ublue-os/bazzite (kernel 7.3.5-ogc2/ogc3 and GNOME fixes only).

### 2026-12-07 weekly watch (2026-11-30 → 2026-12-07)

**AMD eGPU path: Aurora merged last week's open work.** These changes are in Aurora `main` only, not mainline.

- [aurora-silicon/linux#3625](https://github.com/aurora-silicon/linux/pull/3625) (merged 2026-12-01) adds the T8112 32-bit PCIe-C DART profile, keeps the MSI doorbell page out of the tunnel IOVA space, and adds `s2idle_hold_domain` for T8112/T600x tunnels. The doorbell clamp also applies to the T8103 (M1) tunnel DARTs (`apple,t8103-usb4-dart`).
- [aurora-silicon/linux#4461](https://github.com/aurora-silicon/linux/pull/4461) (merged 2026-12-05, from [aurora-silicon/linux#3796](https://github.com/aurora-silicon/linux/pull/3796)) derives the T600x tunnel DART's 32-bit profile from DT `apple,dma-range` instead of a per-SoC check. Open [aurora-silicon/linux#4251](https://github.com/aurora-silicon/linux/pull/4251) moves T6040 to the full 42-bit profile.
- Non-posted-BAR driver fixes merged: amdgpu [aurora-silicon/linux#3518](https://github.com/aurora-silicon/linux/pull/3518) and [aurora-silicon/linux#3487](https://github.com/aurora-silicon/linux/pull/3487) (2026-12-02), radeon [aurora-silicon/linux#3486](https://github.com/aurora-silicon/linux/pull/3486) (2026-12-03). `pci_map_rom()` now uses `ioremap_np()` for non-posted ROM BARs. Still open: [aurora-silicon/linux#4068](https://github.com/aurora-silicon/linux/pull/4068), where `amdgpu_mode_dumb_mmap()` gave plymouthd a SIGBUS on J413 + RX 7900 XTX because scanout BOs were mapped from a non-posted BAR0.
- [aurora-silicon/linux#3894](https://github.com/aurora-silicon/linux/pull/3894) (merged 2026-12-02, fixes [aurora-silicon/linux#3754](https://github.com/aurora-silicon/linux/issues/3754)) makes ReBAR work on Apple TB hosts. Two fixes: `pbus_reassign_bridge_resources()` now releases empty 2 MiB windows held by unused hotplug downstream ports on the TB switch, and `amdgpu_device_resize_fb_bar()` steps down through supported sizes instead of falling back to 256 MiB. Result: 1 GiB BAR0 in a 2 GiB T8112 aperture, 4 GiB BAR0 in an 8 GiB aperture.

**DART/IOMMU and DMA coherency**

- [aurora-silicon/linux#3117](https://github.com/aurora-silicon/linux/pull/3117) (merged) reports `IOMMU_CAP_CACHE_COHERENCY` only for DMA-coherent devices behind unlocked DARTs, so coherency is per device and not assumed.
- [aurora-silicon/linux#3310](https://github.com/aurora-silicon/linux/pull/3310) (merged 2026-12-07): if DART TLB retirement fails on unmap, the domain's streams are stopped (or the kernel panics) and new mappings are refused. Before, the IOVA could be reused while the DART still translated it.
- [aurora-silicon/linux#4652](https://github.com/aurora-silicon/linux/pull/4652) (merged 2026-12-06) validates IOVA bounds and 64-bit page counts in `io-pgtable-dart`.
- [aurora-silicon/linux#4220](https://github.com/aurora-silicon/linux/pull/4220) (merged) restores CIO DART clock protection on wake. [aurora-silicon/linux#3809](https://github.com/aurora-silicon/linux/pull/3809) (merged) restores T6030 port DARTs before noirq retraining. Open [aurora-silicon/linux#3962](https://github.com/aurora-silicon/linux/pull/3962) releases clock protection for every removed USB4 port DART; a J713 hung on the first unplug after a docked sleep.

**Apple PCIe host, USB4 and power management**

- [aurora-silicon/linux#4569](https://github.com/aurora-silicon/linux/pull/4569) (merged): per-device and per-bus sysfs rescans return `-EOPNOTSUPP` on reset-sensitive Apple host bridges. A global `/sys/bus/pci/rescan` still covers TB/USB4 tunnel hosts.
- [aurora-silicon/linux#3495](https://github.com/aurora-silicon/linux/pull/3495) (merged) suppresses L1 substates during sleep and adds a `pm_state_change` hook to `pcie-apple`. [aurora-silicon/linux#4739](https://github.com/aurora-silicon/linux/pull/4739) (merged) sets a 3.146 ms default LTR ceiling for endpoints left at 0 ns.
- M1 (T8103): [aurora-silicon/linux#3223](https://github.com/aurora-silicon/linux/pull/3223) (merged) lets the ATC PCIe power domains power off when idle and fixes PCIe-C reset ordering in `apple_cio_start()`. [aurora-silicon/linux#3551](https://github.com/aurora-silicon/linux/pull/3551) moves the PIODMA nodes under the tunnel nodes, and [aurora-silicon/linux#3845](https://github.com/aurora-silicon/linux/pull/3845) stops `apple-piodma` binding tunneled PCIe-C engines until init/teardown ordering exists. Both were tested on J313 + CalDigit TS5.
- Tunnel DT enablement merged for T6031/T6034 ([aurora-silicon/linux#4014](https://github.com/aurora-silicon/linux/pull/4014)), T6002 ([aurora-silicon/linux#3633](https://github.com/aurora-silicon/linux/pull/3633)) and T6022 ([aurora-silicon/linux#3634](https://github.com/aurora-silicon/linux/pull/3634)).
- Open [aurora-silicon/linux#3959](https://github.com/aurora-silicon/linux/pull/3959) and [aurora-silicon/linux#3960](https://github.com/aurora-silicon/linux/pull/3960): during CIO wake, a router that has gone away is handled as an unplug instead of a panic, and an unplugged peer no longer costs a 34 s wait.
- New lifecycle failures, both open: [aurora-silicon/linux#4767](https://github.com/aurora-silicon/linux/issues/4767), where an attached TB eGPU made M5 Pro reboots hang or panic (22/40 with nouveau bound, 1/15 without), and [aurora-silicon/linux#4725](https://github.com/aurora-silicon/linux/issues/4725), where USB4 firmware link recovery on T6050 + a TB5 enclosure leaves the link in "Dead End" until replug.
- Unchanged and still open: [aurora-silicon/linux#3592](https://github.com/aurora-silicon/linux/pull/3592) (MPS) and [aurora-silicon/linux#2992](https://github.com/aurora-silicon/linux/pull/2992) (external-facing classification).

**Intel and other drivers**

- [aurora-silicon/linux#3520](https://github.com/aurora-silicon/linux/pull/3520) (drm/xe, arm64 16 KiB pages and non-posted LMEM BARs) merged 2026-12-03. It is still host-tested only; no Arc card has been tested.
- [aurora-silicon/linux#3519](https://github.com/aurora-silicon/linux/pull/3519) (nouveau, merged) adds non-posted BARs and non-coherent PCIe DMA. Diagnostic only for this project.

**AsahiLinux/linux**

- `asahi-soc/for-next` (2026-12-03) adds M3 (T8122/T603x) internal PCIe DT nodes and bindings ([00fdfef7c08b](https://github.com/AsahiLinux/linux/commit/00fdfef7c08b)). These are internal PCIe, not USB4 tunnels.
- The `fairydust` branch marks T8103 `ps_atc1_common` always-on as a DP-altmode hack ([a902cbce28b5](https://github.com/AsahiLinux/linux/commit/a902cbce28b5)). This is the opposite of Aurora's idle power-off in [aurora-silicon/linux#3223](https://github.com/aurora-silicon/linux/pull/3223).

**Upstream lists**

- Ilpo Järvinen, "PCI: Resource release fixes and improvements", v1 (2026-12-01) and v2 ([series 1232548](https://patchwork.kernel.org/project/linux-pci/list/?series=1232548), 2026-12-05). BAR-resize rollback releases everything before restoring, the new size is set only after release, and resources with children are not released. This is the same path that [aurora-silicon/linux#3894](https://github.com/aurora-silicon/linux/pull/3894) patches.
- "thunderbolt: Add platform NHI driver and modularize PCIe NHI" v4 ([series 1232764](https://patchwork.kernel.org/project/linux-usb/list/?series=1232764), 2026-12-05): fixes the `nhi_probe()` unwind and adds non-MSI-X interrupt handling. This is the generic base for a non-PCI Apple NHI.
- "PCI: apple: Fix device node leak in `apple_msi_init()`" ([series 1230160](https://patchwork.kernel.org/project/linux-pci/list/?series=1230160)).
- "PCI: Avoid D3 in runtime PM for AMD gfx v12 PCIe switch upstream port" v2 ([series 1234053](https://patchwork.kernel.org/project/linux-pci/list/?series=1234053), AMD, 2026-12-07). The RDNA4 internal switch upstream port [1002:1478] can hang the system when the link above it leaves L1 from D3hot. The port now stays in D0 at runtime; system suspend still uses D3.
- "PCI: Don't move a window's start when it holds a non-power-of-2 resource" v2 ([series 1229406](https://patchwork.kernel.org/project/linux-pci/list/?series=1229406)) and "thunderbolt: Always generate the USB4 host router UUID" v2 ([series 1232431](https://patchwork.kernel.org/project/linux-usb/list/?series=1232431)).
- No new revision of the Apple M1/M2/M3 USB4 series (still v2) or of the bridge-window serialization series (still v3, 2026-11-25).

**Not actionable this week:** NVIDIA/open-gpu-kernel-modules#972 (no activity since 2026-10-03). aurora-silicon/linux#8 (closed). aurora-silicon/m1n1 (CODEOWNERS only). aurora-silicon/u-boot (EFI boot, MTP keyboard and xHCI only). AsahiLinux/m1n1 (kboot reserved-memory naming and the asahi-adt port). AsahiLinux/docs and AsahiLinux/asahi-installer (no commits). ublue-os/bazzite (kernel 7.3.6-ogc2 to ogc4, anti-cheat and Waydroid only).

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
