# Ryzentosh: ASUS Vivobook 16X (M1603QA), Ryzen 7 5800HS, macOS Tahoe 26.7.3

**English** | [Español](README.es.md)

macOS Tahoe boots with Metal acceleration on the AMD integrated GPU, but it is **not stable**: accelerated video, and sometimes the desktop itself, triggers GPU resets. Good for experimenting, not as a daily driver.

Status checked on December 6, 2026, using data from the machine itself.

## Hardware

| Component | Details |
|---|---|
| Laptop | ASUS Vivobook 16X M1603QA |
| BIOS | 308 |
| CPU | AMD Ryzen 7 5800HS, Zen 3 (Cezanne), 8 cores / 16 threads, 3.2 GHz base, 16 MB L3 |
| GPU | Integrated Radeon `1002:1638`, 4 GB VRAM |
| Display | Internal, 1920 × 1200, 60 Hz, AUO panel |
| RAM | 24 GB DDR4-3200 (8 GB Micron + 16 GB ADATA) |
| macOS drive | 960 GB **external USB SSD** at 5 Gb/s (JMicron bridge `152d:0562`) |
| Internal drive | Kingston NV2 1 TB NVMe (SNV2S1000G), running Windows |
| Wi-Fi | Realtek RTL8852BE, Wi-Fi 6 (`10ec:b852`) |
| Bluetooth | Realtek over USB (`13d3:3571`) |
| Audio | Realtek ALC256 |
| Trackpad | ASUE1211 over I2C |
| Keyboard | PS/2 |
| Webcam | Azurewave USB 2.0 HD (`13d3:5463`) |
| Battery | 3888 of 4209 mAh (92%), 38 cycles |

## Software

| | |
|---|---|
| macOS | Tahoe 26.7.3 (25G342), Darwin 25.6.0 |
| OpenCore | 1.0.9 RELEASE (2026-11-10) |
| SMBIOS | MacBookPro16,2 |
| SIP | `csr-active-config` = `030A0000` (partially disabled) |
| SecureBootModel | Disabled |

## ✅ Working

Confirmed in logs or tested by hand.

| Feature | Evidence |
|---|---|
| CPU | 8 cores and 16 threads recognized |
| Internal display and Metal | Native resolution; AMD X5000 and X6000 drivers load. See the GPU faults below |
| Wi-Fi | Connected over 802.11ax on 2.4 GHz, 413 Mb/s link rate, no ping loss (5 of 5) |
| Battery | Charge, capacity and cycle count |
| CPU temperature, frequency and power | Readings in AMD Power Gadget |
| Booting from a USB SSD | 5 Gb/s link |
| Internal NVMe | Detected, SMART OK; the NTFS partition mounts read-only |
| Keyboard and trackpad | Drivers active; the trackpad shows up as a Magic Trackpad 2 |
| Internal speakers and microphone | Tested |
| Bluetooth audio | Tested |
| Webcam | Tested |
| Brightness control | Tested |
| iMessage and FaceTime | Tested |
| macOS updates | Work natively from System Settings (`revpatch=sbvmm`) |

## ⚠️ Partially working

| Feature | What happens |
|---|---|
| **GPU stability** | 20 GPU reset reports remain on disk (Nov 30 to Dec 1). 12 point to VideoToolbox's `VTMTSComputeFunction`. Of the other 8, 6 are from WindowServer |
| **WindowServer** | 10 hang reports. Two ended in a kernel panic: `no successful checkins from WindowServer in 120 seconds` |
| **iPhone over USB-C** | It paired, but keeps disconnecting: every 1 to 3 s on one port (`HS01`), and typically every 30 to 80 s on another (`HS04`) |
| **Bluetooth** | Audio works, but searching does not find devices. The system does register a signal from already known Apple devices; cause not identified |
| **Shutdown** | 6 `shutdown_stall` reports: some shutdowns get stuck |
| **Low Power Mode** | It turns on, but macOS does not manage Ryzen power the way it does Intel's, so expect little effect on the CPU |

## ❌ Not working

| Feature | Reason |
|---|---|
| AirDrop | Tested, does not work. macOS reports it as supported and `awdl0` is active; cause not identified |
| Fan RPM and control | AMD Power Gadget looks for a desktop motherboard chip and gets `Chip ID: FF`. The ASUS EC runs the fans here |
| Apple virtualization (Hypervisor.framework) | `kern.hv_support = 0`; it requires Intel VT-x |
| AsusSMC | Capped at Sonoma (`MaxKernel 23.99.99`), so it does not load on Tahoe |

## 🔍 Detected or configured, not tested

- Sleep: the log shows **no** sleep/wake cycles at all
- HDMI and external displays
- Light sensor
- DRM content

## 🔧 What had to be fixed, and why

### To get the hardware running on macOS

| Problem | Fix | Why |
|---|---|---|
| macOS does not support AMD CPUs | 27 AMD Vanilla patches (24 enabled), core count = 8, `ProvideCurrentCpuInfo`, `DummyPowerManagement` | The kernel expects Intel and reads registers Ryzen lacks |
| Core clocks out of sync | `ForgedInvariant` and the "non-monotonic time" patches (one specific to 26.4+) | Without a synced TSC you get stutter and panics |
| The BIOS gave the iGPU only 496 MB of VRAM | Raised to 4 GB with Smokeless_UMAF. **It edits hidden BIOS settings, so use it at your own risk** | macOS needs more video memory than that default |
| No driver for the Cezanne GPU | `NootedRed` | Adapts Apple's AMD drivers to Vega APUs |
| Tahoe no longer ships AppleHDA | `SimpleHDA` + `AppleALC`, `layout-id` 56 | The first restores the driver; the second adapts it to the ALC256 |
| Realtek Wi-Fi unsupported | `AirPort_RTW89`, `IOSkywalkFamily` and `IO80211FamilyLegacy`, with Apple's IOSkywalk blocked | The driver uses the older Wi-Fi stack, which macOS no longer includes |
| Modified kexts and frameworks | `AMFIPass`, `-amfipassbeta`, partial SIP | Avoids disabling AMFI entirely |
| Lilu plugins not officially supporting this version | `-lilubetaall` | Forces them to load |
| I2C trackpad | `VoodooI2C` + `VoodooI2CHID`, `SSDT-XOSI`, `-vi2c-force-polling` | Uses polling instead of GPIO interrupts |
| Realtek Bluetooth | `RealtekBluetoothFirmware` + `BlueToolFixup` | Uploads firmware and allows a non-Apple chip |
| USB ports | `USBToolBox` + `UTBMap`, `SSDT-USBX`, `SSDT-USB-Reset` | Defines the ports and their power |
| AppleMCEReporter panics | `AppleMCEReporterDisabler` | That driver fails on AMD with some SMBIOS models |

### Changes made after installing

| Problem | Change | Result |
|---|---|---|
| GPU resets from the animated wallpaper | Static wallpaper | Only one later report from the Wallpaper process. **Other resets continued** |
| Unstable WindowServer | Reduce Transparency and Reduce Motion | Less GPU load, but 3 more resets that evening: 2 in Safari and 1 in the Claude app |
| `GenericUSBXHCI` enabled but unused | Disabled | USB still works without it |
| Hard-to-read panics | `keepsyms=1` | Future panics will show function names |
| Hibernation risk | `hibernatemode 0`, `standby 0`, `powernap 0` | Applied on battery and AC |
| iPhone could not complete "Trust" | Switched ports (`HS01` → `HS04`) | Paired, though it still drops. Likely but unconfirmed cause: macOS does not manage the USB-C controller |

## Recommendations

1. Use a static wallpaper and screen saver.
2. Turn off hardware acceleration in Chrome and Electron apps.
3. Play video with software decoding (IINA or VLC).
4. If you need stability, try Sequoia. **I have not tested it on this machine.**

## Configuration

**Boot-args:** `-amfipassbeta -vi2c-force-polling -lilubetaall keepsyms=1`

**ACPI:** SSDT-ALS0, SSDT-EC, SSDT-PLUG-ALT, SSDT-PNLF, SSDT-USB-Reset, SSDT-USBX, SSDT-XOSI (with the `_OSI` → `XOSI` rename)

**UEFI drivers:** apfs_aligned, HfsPlus, OpenCanopy, OpenRuntime, ResetNvramEntry

<details>
<summary><b>Kexts and versions</b></summary>

| Kext | Version |
|---|---|
| Lilu | 1.7.3 |
| AMFIPass | 1.4.1 |
| NootedRed | 0.8.10 |
| AppleALC | 1.9.9 |
| SimpleHDA | 1.0.2 |
| VirtualSMC, SMCBatteryManager, SMCLightSensor | 1.3.9 |
| AMDRyzenCPUPowerManagement | 0.7.2 |
| SMCAMDProcessor | 1.0.1 |
| AirPort_RTW89 (with AirPortRTW89Front) | 0.7.0 |
| OwlyAirLinkBridge | 0.1.0 |
| IOSkywalkFamily | 1.0 |
| IO80211FamilyLegacy | 12.0 |
| RealtekBluetoothFirmware | 1.0.2 |
| BlueToolFixup | 2.7.3 |
| ForgedInvariant | 1.5.0 |
| RestrictEvents | 1.1.7 |
| NVMeFix | 1.1.4 |
| AppleMCEReporterDisabler | 1.2 |
| BrightnessKeys | 1.0.4 |
| USBToolBox / UTBMap | 1.2.0 / 1.1 |
| VoodooI2C / VoodooI2CHID | 2.9.1 / 1.0 |
| VoodooPS2Controller | 2.3.8 |

Not loaded on Tahoe: AsusSMC 1.4.1 and AirPortBrcmNIC (version-capped), GenericUSBXHCI (disabled).

</details>

## Using this EFI

> **The `config.plist` has no valid serial numbers.** Generate your own before using it.

1. Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate values for `MacBookPro16,2`.
2. Under `PlatformInfo → Generic`, fill in `SystemSerialNumber`, `MLB`, `SystemUUID` and `ROM`.
3. Add the [missing files](#missing-files).
4. Copy the `EFI` folder to a USB drive's EFI partition and test from there first.

It is built for the M1603QA. On any other model, at least redo the USB map (`UTBMap`) and check the `layout-id` and core count.

### Missing files

These files are not included because they are Apple's or contain Apple code. **Add them before booting:** the `config.plist` needs them, and OpenCore will not boot macOS without them.

| File | Goes in | Where to get it |
|---|---|---|
| `HfsPlus.efi` | `EFI/OC/Drivers` | [acidanthera/OcBinaryData](https://github.com/acidanthera/OcBinaryData/tree/master/Drivers) |
| `apfs_aligned.efi` | `EFI/OC/Drivers` | [acidanthera/OcBinaryData](https://github.com/acidanthera/OcBinaryData/tree/master/Drivers) |
| `IOSkywalkFamily.kext` | `EFI/OC/Kexts` | [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher/tree/main/payloads/Kexts/Wifi): `IOSkywalkFamily-v1.2.0.zip` |
| `IO80211FamilyLegacy.kext` | `EFI/OC/Kexts` | [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher/tree/main/payloads/Kexts/Wifi): `IO80211FamilyLegacy-v1.0.0.zip` |
| `SimpleHDA.kext` | `EFI/OC/Kexts` | [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA/releases): RELEASE, 1.0.2 |

Unzip the `.zip` files and copy each whole `.kext` without renaming it. `IO80211FamilyLegacy.kext` must keep its `PlugIns` folder.

## Credits

Acidanthera, ChefKiss (NootedRed, ForgedInvariant), AMD-OSX (patches by algrey, CaseySJ, Goldfish64, laobamac, Shaneee, Visual, XLNC and Zormeister), laobamac (SimpleHDA), trulyspinach (SMCAMDProcessor), Dhinak G (AMFIPass, USBToolBox), VoodooI2C and the authors of the Realtek drivers.
