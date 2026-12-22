# XREAL Aura Android XR 主机（axrpuck）

[shinyquagsire23/UniXNU-axrpuck](https://github.com/shinyquagsire23/UniXNU-axrpuck)

<div v-pre>

XREAL Android XR Puck \(Aura\), Qualcomm SXR2330P. visionOS 27.2.1 \(24N124\) reaches the Home View over DisplayPort, tethered: RAM-booted with fastboot boot, root and Data served by a host over USB. Android stays the default boot.

源记录: [porting.toml](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/porting.toml), `84ba62b2aa0681bcf89ccf766397c1457901e69e`.

本页按设备记录自动生成。

| 部分 | 状态 |
| --- | --- |
| [配置](#configuration) | `implemented` |
| [固件与启动](#firmware) | `implemented` |
| [CPU 与中断](#cpu) | `implemented` |
| [内存与 DMA](#memory) | `implemented` |
| [存储与根卷](#storage) | `implemented` |
| [显示](#display) | `implemented` |
| [输入](#input) | `implemented` |
| [GPU](#gpu) | `implemented` |
| [网络](#network) | `implemented` |
| [音频](#audio) | `planned` |
| [电源](#power) | `planned` |
| [镜像组装](#packaging) | `planned` |
| [诊断](#diagnostics) | `implemented` |

## 配置 {#configuration}

`implemented`

组件: `ArmDTPlatform`, `ArmCpu`, `XnuPrelink`, `SoftwareAES`.

### 硬件与依赖 {#configuration-inputs}

- niobe SoC from UniXNU-niobe-common \(sibling checkout\).
- OS profile visionos-27.2.1-24N124: visionOS 27.2.1 userspace; the kernel links Apple's kexts from the iPadOS 27.0.1 \(24A446\) kernel collection.
- The visionOS IPSW for RealityDevice14,1, supplied by the builder.

### 配置 {#configuration-configuration}

- board.toml selects the components, kernel archives, prelink roots, the xnu-12377 patch series and the N301 identity in the ADT; axrpuck\_defconfig sets the kernel options.

### 操作步骤 {#configuration-procedure}

- ./unixnu defconfig axrpuck\_defconfig -D ../UniXNU-axrpuck; ./unixnu status --json -D ../UniXNU-axrpuck

### 开发经验 {#configuration-findings}

- No prelink bindings exist for a RealityDevice kernelcache, so the kernel side stays on 24A446 while userspace is 24N124.
- visionOS daemons need visionOS's own sandbox collections: scripts/patch-sandbox-collections.py puts them in the payload's kernel.

### 完成条件 {#configuration-completion}

- Sources resolve, every selected component has an area, and status shows the intended patch order.

### 当前范围 {#configuration-limits}

- The visionOS profile is not in upstream UniXNU yet.
- feeds.toml resolves the SoC repository from a sibling checkout, not a pinned commit.

### 下一步 {#configuration-next_action}

- Submit the visionOS profile upstream and pin UniXNU-niobe-common by commit.

### 证据 {#configuration-evidence}

- `source`: [Component, archive, prelink and identity selection.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/board.toml)
- `source`: [Replaces the sandbox profile collections with 24N124's.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/scripts/patch-sandbox-collections.py)

## 固件与启动 {#firmware}

`implemented`

组件: `DarwinBoot`.

### 硬件与依赖 {#firmware-inputs}

- Mu-Silicium fork with NiobePkg and axrpuckPkg; the stock ABL loads it with fastboot boot; no stock Qualcomm DXEs.

### 配置 {#firmware-configuration}

- FD\_BASE 0xA7100000, FD\_SIZE 0x300000; boot shim at 0xa8000000; RAM-emulated variables; DEBUG log in the RAM mailbox at 0xc1500000.

### 操作步骤 {#firmware-procedure}

- Pack boot shim, firmware volume, Linux fallback and FAT payload into one kernel image; boot it with fastboot boot only.

### 开发经验 {#firmware-findings}

- The stock ABL rejects a boot.img ramdisk, so the payload travels in the kernel blob and an FDT copy hands it to UniXNURamDiskDxe.
- The UEFI memory map needs the HLOS RAM regions from ABL's FDT; without them DarwinBoot has no room for its window.

### 完成条件 {#firmware-completion}

- The firmware enters the UniXNU menu from the payload and DarwinBoot hands off to XNU.

### 当前范围 {#firmware-limits}

- Tethered only: nothing is installed to flash.

### 下一步 {#firmware-next_action}

- Publish the firmware platform packages.

### 证据 {#firmware-evidence}

- `source`: [First firmware boots, payload discovery and the Android chainload.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/reports/bringup-2026-12-16.md)

## CPU 与中断 {#cpu}

`implemented`

### 硬件与依赖 {#cpu-inputs}

- Six Cortex-A78C r0p2 \(MPIDR 0x000-0x500\), PSCI over SMC through Gunyah, arch timer at 19.2 MHz.

### 配置 {#cpu-configuration}

- smp=1 cpus=5: five cores run XNU, the sixth is kept for the RAM-log escape; cpu0-1 are tagged E, cpu2-5 P.

### 操作步骤 {#cpu-procedure}

- Boot with smp=1 cpus=5 and check that work is scheduled on all five cores.

### 开发经验 {#cpu-findings}

- PAC \(APA=3, GPA=1\) works at EL1 under Gunyah, which meets the arm64e requirement.
- Secondary start needed an MPIDR mask, cache cleaning of what the cores read uncached, and recovery of a lost start-up IPI \(UniXNU-niobe-common\).

### 完成条件 {#cpu-completion}

- Every enabled CPU reaches its entry checkpoint and handles timer interrupts and IPIs.

### 当前范围 {#cpu-limits}

- The sixth core is not used by XNU.

### 下一步 {#cpu-next_action}

- Measure sustained clocks and scheduling under UI load.

### 证据 {#cpu-evidence}

- `source`: [CPU topology and PSCI enable method.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/dts/axrpuck.dts)

## 内存与 DMA {#memory}

`implemented`

### 硬件与依赖 {#memory-inputs}

- 16 GiB DRAM; low window at 0x80000000 with firmware carve-outs; UEFI map generated from xbl\_config and ABL's FDT.

### 配置 {#memory-configuration}

- owned\_memory\_size 0x100000000 \(4 GiB\), placed by DarwinBoot in the largest conventional run.
- Private apps SMMU domains for the display and USB masters.

### 操作步骤 {#memory-procedure}

- Compare DarwinBoot's memory map with the UEFI map before the first kernel entry.

### 开发经验 {#memory-findings}

- Reading some no-map carve-outs resets the SoC, so XNU must not touch unlisted regions.

### 完成条件 {#memory-completion}

- All hand-off regions are accounted for and XNU allocates only from usable ranges.

### 当前范围 {#memory-limits}

- XNU owns 4 GiB of the 16 GiB.

### 下一步 {#memory-next_action}

- Grow the XNU window.

### 证据 {#memory-evidence}

- `source`: [Board SMMU domains.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckSmmu.cpp)

## 存储与根卷 {#storage}

`implemented`

组件: `AppleKeyStoreState`.

### 硬件与依赖 {#storage-inputs}

- UFS holds Android, which must stay the default boot; there is no EDL recovery.

### 配置 {#storage-configuration}

- No UFS node in the DTS. qcom-usb-block=1 attaches a block device served by a host over USB: the unmodified visionOS System image read-only, and a writable Data container.

### 操作步骤 {#storage-procedure}

- Start the block server on the host, then boot; root matches the partition UUID in \[payload.adt\].

### 开发经验 {#storage-findings}

- Any flash write path is a brick risk without EDL, so UniXNU never touches UFS.
- APFS mounts the sealed 24N124 System volume unmodified.

### 完成条件 {#storage-completion}

- XNU mounts the visionOS root and Data without touching UFS.

### 当前范围 {#storage-limits}

- Needs a tethered host; loading the shared cache dominates boot time.
- No on-device storage.

### 下一步 {#storage-next_action}

- Speed up the block bridge.

### 证据 {#storage-evidence}

- `source`: [Starts the USB block bridge before root matching.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/patches/xnu-12377/niobe-usb-block-start.patch)

## 显示 {#display}

`implemented`

组件: `GopFramebuffer`.

### 硬件与依赖 {#display-inputs}

- No panel. DisplayPort alt mode on USB-C port 0 \(MDSS0, 2 lanes\), HPD and pin assignment from the ADSP.

### 配置 {#display-configuration}

- adsp=2 ucsi=1 dp=4: the DPU scans a 1920x1080 60 Hz RGB framebuffer out over DisplayPort; compositor swaps are copied into it by the CPU.

### 操作步骤 {#display-procedure}

- Boot with adsp=2 ucsi=1 dp=4 and a DisplayPort sink on port 0.

### 开发经验 {#display-findings}

- Full-frame scanout needs RPMh bandwidth votes; without them the DPU underflows and CPU memory throughput collapses.
- The bootloader leaves UBWC and CDP state in DMA0 that must be cleared for a linear framebuffer.
- The compositor starts only with stand-ins for the headset's display services and the virtual RealityDevice product ID.

### 完成条件 {#display-completion}

- The visionOS Home View is visible on a DisplayPort sink.

### 当前范围 {#display-limits}

- Mono 1080p60 on a monitor; the glasses' side-by-side mode is not driven.
- Copies are not synchronized with scanout, so frames can tear.

### 下一步 {#display-next_action}

- Drive the glasses at 3840x1200 side by side.

### 证据 {#display-evidence}

- `source`: [DisplayPort bring-up, bandwidth votes and DPU scanout.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckDp.cpp)

## 输入 {#input}

`implemented`

### 硬件与依赖 {#input-inputs}

- Azoteq IQS9150 trackpad on I2C \(address 0x56\) and three buttons read through the PMICs: home/power, volume up, volume down.

### 配置 {#input-configuration}

- touch \(default 3\) publishes a pointer with scrolling; buttons \(default 2\) maps home to a Digital Crown press and the volume pair to Crown turns.

### 操作步骤 {#input-procedure}

- Move the pointer and open an app from the Home View; press home to return.

### 开发经验 {#input-findings}

- visionOS takes the board for a virtual device and drops pointer events until its trackpad support flag is set.
- The Crown service needs an inner physical HID collection, or no event leaves the kernel.

### 完成条件 {#input-completion}

- The pointer, scrolling, home and Crown turns work in visionOS.

### 当前范围 {#input-limits}

- No head, eye or hand tracking.
- The top button has no equivalent.

### 下一步 {#input-next_action}

- Read the glasses' IMU for head tracking.

### 证据 {#input-evidence}

- `source`: [HID pointer service.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckTouchHid.cpp)
- `source`: [Button polling and Crown mapping.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckButtons.cpp)

## GPU {#gpu}

`implemented`

### 硬件与依赖 {#gpu-inputs}

- Adreno 831 \(gen8\_4\_0, chip ID 0x44050100\) with the device's own gen80000 SQE, GMU, AQE and zap firmware.

### 配置 {#gpu-configuration}

- Adreno830 kernel driver from UniXNU-niobe-common with this board's glue; AdrenoMetal and Turnip in userspace, loaded from the GPU add-on.

### 操作步骤 {#gpu-procedure}

- Build with scripts/build-axrpuck-gpu.py and scripts/build-axrpuck-gpu-userspace.py, then boot with the GPU add-on.

### 开发经验 {#gpu-findings}

- Pages returned to the default cacheable attribute left stale command words in memory; write-combine is re-asserted before each submission.
- visionOS's sandbox refuses the driver's user client to apps unless the grant also covers mapping its memory.

### 完成条件 {#gpu-completion}

- RealityKit renders the Home View and apps through Metal.

### 当前范围 {#gpu-limits}

- Occasional command-processor hangs are recovered, not eliminated.
- AdrenoMetal is deprecated upstream; NativeMetal does not support this GPU.

### 下一步 {#gpu-next_action}

- Port NativeMetal to the Adreno 831.

### 证据 {#gpu-evidence}

- `source`: [Board glue of the Adreno830 driver.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckGpuBoard.cpp)

## 网络 {#network}

`implemented`

### 硬件与依赖 {#network-inputs}

- USB host on port 0 \(DWC3 at 0xa600000\); Wi-Fi and Bluetooth on the puck.

### 配置 {#network-configuration}

- usbh=1 runs Apple's xHCI driver on port 0 with its own SMMU domain; USB Ethernet uses Apple's CDC NCM and ECM drivers.

### 操作步骤 {#network-procedure}

- Boot with usbh=1 and a USB Ethernet adapter on port 0; check en0 for a DHCP address.

### 开发经验 {#network-findings}

- Only event ring 0 has an interrupt line, so rings 1 and 2 are polled.

### 完成条件 {#network-completion}

- visionOS is online over USB Ethernet.

### 当前范围 {#network-limits}

- High speed only, no SuperSpeed.
- No Wi-Fi or Bluetooth.

### 下一步 {#network-next_action}

- Bring up SuperSpeed on the combo PHY.

### 证据 {#network-evidence}

- `source`: [USB host bring-up on port 0.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckUsbHost.cpp)

## 音频 {#audio}

`planned`

### 硬件与依赖 {#audio-inputs}

- No speaker on the puck; audio goes to the DisplayPort sink or the glasses.

### 配置 {#audio-configuration}

- aud=1 loads a CoreAudio driver with one 48 kHz output that measures the mix and discards it.

### 操作步骤 {#audio-procedure}

- Boot with aud=1 and the audio add-on; trigger an interface sound and read the driver's peak meter.

### 开发经验 {#audio-findings}

- A union mount lists a replaced bundle twice, so VirtualAudio is mounted over its bundle, not its folder.

### 完成条件 {#audio-completion}

- Interface sounds are audible on the DisplayPort sink.

### 当前范围 {#audio-limits}

- No audible output.

### 下一步 {#audio-next_action}

- Route audio to DisplayPort through the ADSP.

### 证据 {#audio-evidence}

- `source`: [Null-sink CoreAudio driver.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/hal/AxrpuckAudio/README.md)

## 电源 {#power}

`planned`

### 硬件与依赖 {#power-inputs}

- Battery and charging under PMIC and ADSP firmware; Gunyah owns reset and the watchdog.

### 配置 {#power-configuration}

- thermal=2 reads the temperature sensors and drives the fan; cf=1 enables CPU frequency control; reset goes through PSCI.

### 操作步骤 {#power-procedure}

- Boot with thermal=2 and watch the temperature and fan log.

### 开发经验 {#power-findings}

- The fan and temperature sensors work.
- Long runs drain the battery even on wall power.

### 完成条件 {#power-completion}

- Charging, thermal control, reset and shutdown work under visionOS.

### 当前范围 {#power-limits}

- No battery reporting, charge control or sleep.

### 下一步 {#power-next_action}

- Find why the battery drains on wall power.

### 证据 {#power-evidence}

- `source`: [Temperature sensors and fan control.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckThermal.cpp)

## 镜像组装 {#packaging}

`planned`

### 硬件与依赖 {#packaging-inputs}

- Boot image: shim, firmware volume, Linux fallback and the compressed FAT payload.

### 配置 {#packaging-configuration}

- The upstream bootimg path is not used: the ABL rejects boot.img ramdisks and vendor\_boot must stay stock.

### 操作步骤 {#packaging-procedure}

- ./unixnu build kernel payload -D ../UniXNU-axrpuck, then pack the payload into the kernel image.

### 开发经验 {#packaging-findings}

- fastboot accepts images up to 768 MiB, which is enough for kernel, add-on and trust cache.

### 完成条件 {#packaging-completion}

- scripts/package.sh produces an image that boots with fastboot boot.

### 当前范围 {#packaging-limits}

- The boot image packer and the USB block server live outside this repository, so it cannot be built from here alone.
- The CI packaging workflow is still the template.

### 下一步 {#packaging-next_action}

- Move the packer into this repository.

### 证据 {#packaging-evidence}

按下一步操作收集证据。

## 诊断 {#diagnostics}

`implemented`

### 硬件与依赖 {#diagnostics-inputs}

- No UART. USB port 1 and a RAM mailbox at 0xc1500000.

### 配置 {#diagnostics-configuration}

- qcom-usb-debug=1 streams the kernel log over a USB serial port; qcom-usb-ctl=1 accepts control commands from the host, including screenshots and reset.

### 操作步骤 {#diagnostics-procedure}

- Attach a host to port 1 and read the serial device from boot.

### 开发经验 {#diagnostics-findings}

- DRAM does not survive a reset, so a log must leave the device before one.
- niobe-panic-reset=1 drains the log and resets after a panic.

### 完成条件 {#diagnostics-completion}

- Kernel and unified logs are readable from the host for the whole boot.

### 当前范围 {#diagnostics-limits}

- The mailbox is readable only when firmware chainloads Android without a reset.

### 下一步 {#diagnostics-next_action}

- Keep the USB link alive across host reconnects.

### 证据 {#diagnostics-evidence}

- `source`: [Log drain and PSCI reset after a panic.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/patches/xnu-12377/niobe-panic-psci-reset.patch)

</div>
