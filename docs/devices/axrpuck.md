# XREAL Aura Android XR puck \(axrpuck\)

[shinyquagsire23/UniXNU-axrpuck](https://github.com/shinyquagsire23/UniXNU-axrpuck)

<div v-pre>

XREAL Android XR Puck \(Aura\), Qualcomm SXR2330P. visionOS 27.2.1 \(24N124\) reaches the Home View over DisplayPort, tethered: RAM-booted with fastboot boot, root and Data served by a host over USB. Android stays the default boot.

Source record: [porting.toml](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/porting.toml), `84ba62b2aa0681bcf89ccf766397c1457901e69e`.

This page is generated from the device record.

| Area | Status |
| --- | --- |
| [Configuration](#configuration) | `implemented` |
| [Firmware and boot](#firmware) | `implemented` |
| [CPU and interrupts](#cpu) | `implemented` |
| [Memory and DMA](#memory) | `implemented` |
| [Storage and root](#storage) | `implemented` |
| [Display](#display) | `implemented` |
| [Input](#input) | `implemented` |
| [GPU](#gpu) | `implemented` |
| [Network](#network) | `implemented` |
| [Audio](#audio) | `planned` |
| [Power](#power) | `planned` |
| [Image assembly](#packaging) | `planned` |
| [Diagnostics](#diagnostics) | `implemented` |

## Configuration {#configuration}

`implemented`

Components: `ArmDTPlatform`, `ArmCpu`, `XnuPrelink`, `SoftwareAES`.

### Hardware and dependencies {#configuration-inputs}

- niobe SoC from UniXNU-niobe-common \(sibling checkout\).
- OS profile visionos-27.2.1-24N124: visionOS 27.2.1 userspace; the kernel links Apple's kexts from the iPadOS 27.0.1 \(24A446\) kernel collection.
- The visionOS IPSW for RealityDevice14,1, supplied by the builder.

### Configuration {#configuration-configuration}

- board.toml selects the components, kernel archives, prelink roots, the xnu-12377 patch series and the N301 identity in the ADT; axrpuck\_defconfig sets the kernel options.

### Procedure {#configuration-procedure}

- ./unixnu defconfig axrpuck\_defconfig -D ../UniXNU-axrpuck; ./unixnu status --json -D ../UniXNU-axrpuck

### Development findings {#configuration-findings}

- No prelink bindings exist for a RealityDevice kernelcache, so the kernel side stays on 24A446 while userspace is 24N124.
- visionOS daemons need visionOS's own sandbox collections: scripts/patch-sandbox-collections.py puts them in the payload's kernel.

### Completion criteria {#configuration-completion}

- Sources resolve, every selected component has an area, and status shows the intended patch order.

### Current limits {#configuration-limits}

- The visionOS profile is not in upstream UniXNU yet.
- feeds.toml resolves the SoC repository from a sibling checkout, not a pinned commit.

### Next action {#configuration-next_action}

- Submit the visionOS profile upstream and pin UniXNU-niobe-common by commit.

### Evidence {#configuration-evidence}

- `source`: [Component, archive, prelink and identity selection.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/board.toml)
- `source`: [Replaces the sandbox profile collections with 24N124's.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/scripts/patch-sandbox-collections.py)

## Firmware and boot {#firmware}

`implemented`

Components: `DarwinBoot`.

### Hardware and dependencies {#firmware-inputs}

- Mu-Silicium fork with NiobePkg and axrpuckPkg; the stock ABL loads it with fastboot boot; no stock Qualcomm DXEs.

### Configuration {#firmware-configuration}

- FD\_BASE 0xA7100000, FD\_SIZE 0x300000; boot shim at 0xa8000000; RAM-emulated variables; DEBUG log in the RAM mailbox at 0xc1500000.

### Procedure {#firmware-procedure}

- Pack boot shim, firmware volume, Linux fallback and FAT payload into one kernel image; boot it with fastboot boot only.

### Development findings {#firmware-findings}

- The stock ABL rejects a boot.img ramdisk, so the payload travels in the kernel blob and an FDT copy hands it to UniXNURamDiskDxe.
- The UEFI memory map needs the HLOS RAM regions from ABL's FDT; without them DarwinBoot has no room for its window.

### Completion criteria {#firmware-completion}

- The firmware enters the UniXNU menu from the payload and DarwinBoot hands off to XNU.

### Current limits {#firmware-limits}

- Tethered only: nothing is installed to flash.

### Next action {#firmware-next_action}

- Publish the firmware platform packages.

### Evidence {#firmware-evidence}

- `source`: [First firmware boots, payload discovery and the Android chainload.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/reports/bringup-2026-12-16.md)

## CPU and interrupts {#cpu}

`implemented`

### Hardware and dependencies {#cpu-inputs}

- Six Cortex-A78C r0p2 \(MPIDR 0x000-0x500\), PSCI over SMC through Gunyah, arch timer at 19.2 MHz.

### Configuration {#cpu-configuration}

- smp=1 cpus=5: five cores run XNU, the sixth is kept for the RAM-log escape; cpu0-1 are tagged E, cpu2-5 P.

### Procedure {#cpu-procedure}

- Boot with smp=1 cpus=5 and check that work is scheduled on all five cores.

### Development findings {#cpu-findings}

- PAC \(APA=3, GPA=1\) works at EL1 under Gunyah, which meets the arm64e requirement.
- Secondary start needed an MPIDR mask, cache cleaning of what the cores read uncached, and recovery of a lost start-up IPI \(UniXNU-niobe-common\).

### Completion criteria {#cpu-completion}

- Every enabled CPU reaches its entry checkpoint and handles timer interrupts and IPIs.

### Current limits {#cpu-limits}

- The sixth core is not used by XNU.

### Next action {#cpu-next_action}

- Measure sustained clocks and scheduling under UI load.

### Evidence {#cpu-evidence}

- `source`: [CPU topology and PSCI enable method.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/dts/axrpuck.dts)

## Memory and DMA {#memory}

`implemented`

### Hardware and dependencies {#memory-inputs}

- 16 GiB DRAM; low window at 0x80000000 with firmware carve-outs; UEFI map generated from xbl\_config and ABL's FDT.

### Configuration {#memory-configuration}

- owned\_memory\_size 0x100000000 \(4 GiB\), placed by DarwinBoot in the largest conventional run.
- Private apps SMMU domains for the display and USB masters.

### Procedure {#memory-procedure}

- Compare DarwinBoot's memory map with the UEFI map before the first kernel entry.

### Development findings {#memory-findings}

- Reading some no-map carve-outs resets the SoC, so XNU must not touch unlisted regions.

### Completion criteria {#memory-completion}

- All hand-off regions are accounted for and XNU allocates only from usable ranges.

### Current limits {#memory-limits}

- XNU owns 4 GiB of the 16 GiB.

### Next action {#memory-next_action}

- Grow the XNU window.

### Evidence {#memory-evidence}

- `source`: [Board SMMU domains.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckSmmu.cpp)

## Storage and root {#storage}

`implemented`

Components: `AppleKeyStoreState`.

### Hardware and dependencies {#storage-inputs}

- UFS holds Android, which must stay the default boot; there is no EDL recovery.

### Configuration {#storage-configuration}

- No UFS node in the DTS. qcom-usb-block=1 attaches a block device served by a host over USB: the unmodified visionOS System image read-only, and a writable Data container.

### Procedure {#storage-procedure}

- Start the block server on the host, then boot; root matches the partition UUID in \[payload.adt\].

### Development findings {#storage-findings}

- Any flash write path is a brick risk without EDL, so UniXNU never touches UFS.
- APFS mounts the sealed 24N124 System volume unmodified.

### Completion criteria {#storage-completion}

- XNU mounts the visionOS root and Data without touching UFS.

### Current limits {#storage-limits}

- Needs a tethered host; loading the shared cache dominates boot time.
- No on-device storage.

### Next action {#storage-next_action}

- Speed up the block bridge.

### Evidence {#storage-evidence}

- `source`: [Starts the USB block bridge before root matching.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/patches/xnu-12377/niobe-usb-block-start.patch)

## Display {#display}

`implemented`

Components: `GopFramebuffer`.

### Hardware and dependencies {#display-inputs}

- No panel. DisplayPort alt mode on USB-C port 0 \(MDSS0, 2 lanes\), HPD and pin assignment from the ADSP.

### Configuration {#display-configuration}

- adsp=2 ucsi=1 dp=4: the DPU scans a 1920x1080 60 Hz RGB framebuffer out over DisplayPort; compositor swaps are copied into it by the CPU.

### Procedure {#display-procedure}

- Boot with adsp=2 ucsi=1 dp=4 and a DisplayPort sink on port 0.

### Development findings {#display-findings}

- Full-frame scanout needs RPMh bandwidth votes; without them the DPU underflows and CPU memory throughput collapses.
- The bootloader leaves UBWC and CDP state in DMA0 that must be cleared for a linear framebuffer.
- The compositor starts only with stand-ins for the headset's display services and the virtual RealityDevice product ID.

### Completion criteria {#display-completion}

- The visionOS Home View is visible on a DisplayPort sink.

### Current limits {#display-limits}

- Mono 1080p60 on a monitor; the glasses' side-by-side mode is not driven.
- Copies are not synchronized with scanout, so frames can tear.

### Next action {#display-next_action}

- Drive the glasses at 3840x1200 side by side.

### Evidence {#display-evidence}

- `source`: [DisplayPort bring-up, bandwidth votes and DPU scanout.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckDp.cpp)

## Input {#input}

`implemented`

### Hardware and dependencies {#input-inputs}

- Azoteq IQS9150 trackpad on I2C \(address 0x56\) and three buttons read through the PMICs: home/power, volume up, volume down.

### Configuration {#input-configuration}

- touch \(default 3\) publishes a pointer with scrolling; buttons \(default 2\) maps home to a Digital Crown press and the volume pair to Crown turns.

### Procedure {#input-procedure}

- Move the pointer and open an app from the Home View; press home to return.

### Development findings {#input-findings}

- visionOS takes the board for a virtual device and drops pointer events until its trackpad support flag is set.
- The Crown service needs an inner physical HID collection, or no event leaves the kernel.

### Completion criteria {#input-completion}

- The pointer, scrolling, home and Crown turns work in visionOS.

### Current limits {#input-limits}

- No head, eye or hand tracking.
- The top button has no equivalent.

### Next action {#input-next_action}

- Read the glasses' IMU for head tracking.

### Evidence {#input-evidence}

- `source`: [HID pointer service.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckTouchHid.cpp)
- `source`: [Button polling and Crown mapping.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckButtons.cpp)

## GPU {#gpu}

`implemented`

### Hardware and dependencies {#gpu-inputs}

- Adreno 831 \(gen8\_4\_0, chip ID 0x44050100\) with the device's own gen80000 SQE, GMU, AQE and zap firmware.

### Configuration {#gpu-configuration}

- Adreno830 kernel driver from UniXNU-niobe-common with this board's glue; AdrenoMetal and Turnip in userspace, loaded from the GPU add-on.

### Procedure {#gpu-procedure}

- Build with scripts/build-axrpuck-gpu.py and scripts/build-axrpuck-gpu-userspace.py, then boot with the GPU add-on.

### Development findings {#gpu-findings}

- Pages returned to the default cacheable attribute left stale command words in memory; write-combine is re-asserted before each submission.
- visionOS's sandbox refuses the driver's user client to apps unless the grant also covers mapping its memory.

### Completion criteria {#gpu-completion}

- RealityKit renders the Home View and apps through Metal.

### Current limits {#gpu-limits}

- Occasional command-processor hangs are recovered, not eliminated.
- AdrenoMetal is deprecated upstream; NativeMetal does not support this GPU.

### Next action {#gpu-next_action}

- Port NativeMetal to the Adreno 831.

### Evidence {#gpu-evidence}

- `source`: [Board glue of the Adreno830 driver.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckGpuBoard.cpp)

## Network {#network}

`implemented`

### Hardware and dependencies {#network-inputs}

- USB host on port 0 \(DWC3 at 0xa600000\); Wi-Fi and Bluetooth on the puck.

### Configuration {#network-configuration}

- usbh=1 runs Apple's xHCI driver on port 0 with its own SMMU domain; USB Ethernet uses Apple's CDC NCM and ECM drivers.

### Procedure {#network-procedure}

- Boot with usbh=1 and a USB Ethernet adapter on port 0; check en0 for a DHCP address.

### Development findings {#network-findings}

- Only event ring 0 has an interrupt line, so rings 1 and 2 are polled.

### Completion criteria {#network-completion}

- visionOS is online over USB Ethernet.

### Current limits {#network-limits}

- High speed only, no SuperSpeed.
- No Wi-Fi or Bluetooth.

### Next action {#network-next_action}

- Bring up SuperSpeed on the combo PHY.

### Evidence {#network-evidence}

- `source`: [USB host bring-up on port 0.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckUsbHost.cpp)

## Audio {#audio}

`planned`

### Hardware and dependencies {#audio-inputs}

- No speaker on the puck; audio goes to the DisplayPort sink or the glasses.

### Configuration {#audio-configuration}

- aud=1 loads a CoreAudio driver with one 48 kHz output that measures the mix and discards it.

### Procedure {#audio-procedure}

- Boot with aud=1 and the audio add-on; trigger an interface sound and read the driver's peak meter.

### Development findings {#audio-findings}

- A union mount lists a replaced bundle twice, so VirtualAudio is mounted over its bundle, not its folder.

### Completion criteria {#audio-completion}

- Interface sounds are audible on the DisplayPort sink.

### Current limits {#audio-limits}

- No audible output.

### Next action {#audio-next_action}

- Route audio to DisplayPort through the ADSP.

### Evidence {#audio-evidence}

- `source`: [Null-sink CoreAudio driver.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/hal/AxrpuckAudio/README.md)

## Power {#power}

`planned`

### Hardware and dependencies {#power-inputs}

- Battery and charging under PMIC and ADSP firmware; Gunyah owns reset and the watchdog.

### Configuration {#power-configuration}

- thermal=2 reads the temperature sensors and drives the fan; cf=1 enables CPU frequency control; reset goes through PSCI.

### Procedure {#power-procedure}

- Boot with thermal=2 and watch the temperature and fan log.

### Development findings {#power-findings}

- The fan and temperature sensors work.
- Long runs drain the battery even on wall power.

### Completion criteria {#power-completion}

- Charging, thermal control, reset and shutdown work under visionOS.

### Current limits {#power-limits}

- No battery reporting, charge control or sleep.

### Next action {#power-next_action}

- Find why the battery drains on wall power.

### Evidence {#power-evidence}

- `source`: [Temperature sensors and fan control.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/package/AxrpuckThermal.cpp)

## Image assembly {#packaging}

`planned`

### Hardware and dependencies {#packaging-inputs}

- Boot image: shim, firmware volume, Linux fallback and the compressed FAT payload.

### Configuration {#packaging-configuration}

- The upstream bootimg path is not used: the ABL rejects boot.img ramdisks and vendor\_boot must stay stock.

### Procedure {#packaging-procedure}

- ./unixnu build kernel payload -D ../UniXNU-axrpuck, then pack the payload into the kernel image.

### Development findings {#packaging-findings}

- fastboot accepts images up to 768 MiB, which is enough for kernel, add-on and trust cache.

### Completion criteria {#packaging-completion}

- scripts/package.sh produces an image that boots with fastboot boot.

### Current limits {#packaging-limits}

- The boot image packer and the USB block server live outside this repository, so it cannot be built from here alone.
- The CI packaging workflow is still the template.

### Next action {#packaging-next_action}

- Move the packer into this repository.

### Evidence {#packaging-evidence}

Collect evidence using the next action.

## Diagnostics {#diagnostics}

`implemented`

### Hardware and dependencies {#diagnostics-inputs}

- No UART. USB port 1 and a RAM mailbox at 0xc1500000.

### Configuration {#diagnostics-configuration}

- qcom-usb-debug=1 streams the kernel log over a USB serial port; qcom-usb-ctl=1 accepts control commands from the host, including screenshots and reset.

### Procedure {#diagnostics-procedure}

- Attach a host to port 1 and read the serial device from boot.

### Development findings {#diagnostics-findings}

- DRAM does not survive a reset, so a log must leave the device before one.
- niobe-panic-reset=1 drains the log and resets after a panic.

### Completion criteria {#diagnostics-completion}

- Kernel and unified logs are readable from the host for the whole boot.

### Current limits {#diagnostics-limits}

- The mailbox is readable only when firmware chainloads Android without a reset.

### Next action {#diagnostics-next_action}

- Keep the USB link alive across host reconnects.

### Evidence {#diagnostics-evidence}

- `source`: [Log drain and PSCI reset after a panic.](https://github.com/shinyquagsire23/UniXNU-axrpuck/blob/84ba62b2aa0681bcf89ccf766397c1457901e69e/patches/xnu-12377/niobe-panic-psci-reset.patch)

</div>
