# Ryzentosh: ASUS Vivobook 16X (M1603QA), Ryzen 7 5800HS, macOS Tahoe 26.7.3

[English](README.md) | **Español**

macOS Tahoe arranca y tiene aceleración Metal en la gráfica integrada AMD, pero **no es estable**: el video acelerado y a veces el propio escritorio provocan reinicios de GPU. Sirve para experimentar, no como equipo principal.

Estado revisado el 6 de diciembre de 2026 con los datos del propio equipo.

## Hardware

| Componente | Detalle |
|---|---|
| Portátil | ASUS Vivobook 16X M1603QA |
| BIOS | 308 |
| CPU | AMD Ryzen 7 5800HS, Zen 3 (Cezanne), 8 núcleos / 16 hilos, base 3.2 GHz, 16 MB L3 |
| GPU | Radeon integrada `1002:1638`, 4 GB de VRAM |
| Pantalla | Interna, 1920 × 1200, 60 Hz, panel AUO |
| RAM | 24 GB DDR4-3200 (8 GB Micron + 16 GB ADATA) |
| Disco de macOS | SSD de 960 GB **externo por USB** a 5 Gb/s (puente JMicron `152d:0562`) |
| Disco interno | NVMe Kingston NV2 1 TB (SNV2S1000G), con Windows |
| WiFi | Realtek RTL8852BE, WiFi 6 (`10ec:b852`) |
| Bluetooth | Realtek por USB (`13d3:3571`) |
| Audio | Realtek ALC256 |
| Trackpad | ASUE1211 por I2C |
| Teclado | PS/2 |
| Cámara | Azurewave USB 2.0 HD (`13d3:5463`) |
| Batería | 3888 de 4209 mAh (92 %), 38 ciclos |

## Software

| | |
|---|---|
| macOS | Tahoe 26.7.3 (25G342), Darwin 25.6.0 |
| OpenCore | 1.0.9 RELEASE (2026-11-10) |
| SMBIOS | MacBookPro16,2 |
| SIP | `csr-active-config` = `030A0000` (parcialmente desactivado) |
| SecureBootModel | Disabled |

## ✅ Funciona

Comprobado en los registros o probado a mano.

| Función | Evidencia |
|---|---|
| CPU | 8 núcleos y 16 hilos reconocidos |
| Pantalla interna y Metal | Resolución nativa; cargan los drivers AMD X5000 y X6000. Ver los fallos de GPU más abajo |
| WiFi | Conectado en 802.11ax a 2.4 GHz, 413 Mb/s de enlace, ping sin pérdidas (5 de 5) |
| Batería | Carga, capacidad y ciclos |
| Temperatura, frecuencia y consumo de CPU | Lecturas en AMD Power Gadget |
| Arranque desde SSD USB | Enlace a 5 Gb/s |
| NVMe interno | Detectado, SMART correcto; la partición NTFS se monta en solo lectura |
| Teclado y trackpad | Drivers activos; el trackpad se presenta como Magic Trackpad 2 |
| Altavoces y micrófono internos | Probados |
| Audio por Bluetooth | Probado |
| Cámara | Probada |
| Control de brillo | Probado |
| iMessage y FaceTime | Probados |
| Actualizaciones de macOS | Funcionan de forma nativa desde Ajustes (`revpatch=sbvmm`) |

## ⚠️ Funciona a medias

| Función | Qué pasa |
|---|---|
| **Estabilidad de la GPU** | Quedan 20 informes de reinicio de GPU (30 nov a 1 dic). 12 apuntan a `VTMTSComputeFunction`, de VideoToolbox. De los otros 8, 6 son de WindowServer |
| **WindowServer** | 10 informes de cuelgue. Dos acabaron en kernel panic: `no successful checkins from WindowServer in 120 seconds` |
| **iPhone por USB-C** | Se emparejó, pero se desconecta: cada 1 a 3 s en un puerto (`HS01`) y, por lo general, cada 30 a 80 s en otro (`HS04`) |
| **Bluetooth** | El audio funciona, pero al buscar no encuentra equipos. El sistema sí registra señal de dispositivos Apple ya conocidos; causa sin identificar |
| **Apagado** | 6 informes `shutdown_stall`: algunos apagados se atascan |
| **Modo de bajo consumo** | Se activa, pero macOS no gestiona la energía de un Ryzen como la de un Intel, así que se espera poco efecto en la CPU |

## ❌ No funciona

| Función | Motivo |
|---|---|
| AirDrop | Probado, no funciona. macOS lo da por compatible y `awdl0` está activo; causa sin identificar |
| RPM y control de ventiladores | AMD Power Gadget busca un chip de placas de escritorio y devuelve `Chip ID: FF`. Aquí los maneja el EC de ASUS |
| Virtualización de Apple (Hypervisor.framework) | `kern.hv_support = 0`; requiere Intel VT-x |
| AsusSMC | Limitado a Sonoma (`MaxKernel 23.99.99`), no carga en Tahoe |

## 🔍 Detectado o configurado, sin probar

- Reposo: el registro no muestra **ningún** ciclo de reposo y reactivación
- HDMI y monitores externos
- Sensor de luz
- Contenido con DRM

## 🔧 Qué se tuvo que arreglar y por qué

### Para que el hardware funcione en macOS

| Problema | Solución | Por qué |
|---|---|---|
| macOS no soporta CPU AMD | 27 parches AMD Vanilla (24 activos), núcleos = 8, `ProvideCurrentCpuInfo`, `DummyPowerManagement` | El kernel espera un Intel y lee registros que Ryzen no tiene |
| Relojes de los núcleos desincronizados | `ForgedInvariant` y parches "non-monotonic time" (uno específico para 26.4+) | Sin un TSC sincronizado hay tirones y panics |
| La BIOS solo daba 496 MB de VRAM a la gráfica | Subida a 4 GB con Smokeless_UMAF. **Modifica ajustes ocultos de la BIOS: úsalo bajo tu propio riesgo** | macOS necesita más memoria de video que ese valor de fábrica |
| Sin driver para la gráfica Cezanne | `NootedRed` | Adapta los drivers AMD de Apple a las APU Vega |
| Tahoe ya no trae AppleHDA | `SimpleHDA` + `AppleALC`, `layout-id` 56 | El primero repone el driver; el segundo lo adapta al ALC256 |
| WiFi Realtek sin soporte | `AirPort_RTW89`, `IOSkywalkFamily` e `IO80211FamilyLegacy`, con el IOSkywalk de Apple bloqueado | El driver usa la pila WiFi anterior, que macOS ya no incluye |
| Kexts y frameworks modificados | `AMFIPass`, `-amfipassbeta`, SIP parcial | Evita desactivar AMFI por completo |
| Plugins de Lilu sin soporte oficial para esta versión | `-lilubetaall` | Los obliga a cargar |
| Trackpad I2C | `VoodooI2C` + `VoodooI2CHID`, `SSDT-XOSI`, `-vi2c-force-polling` | Usa sondeo en lugar de interrupciones GPIO |
| Bluetooth Realtek | `RealtekBluetoothFirmware` + `BlueToolFixup` | Carga el firmware y permite un chip que no es de Apple |
| Puertos USB | `USBToolBox` + `UTBMap`, `SSDT-USBX`, `SSDT-USB-Reset` | Define los puertos y su alimentación |
| Panics de AppleMCEReporter | `AppleMCEReporterDisabler` | Ese driver falla en AMD con algunos SMBIOS |

### Ajustes hechos después de instalar

| Problema | Cambio | Resultado |
|---|---|---|
| Reinicios de GPU por el fondo animado | Fondo de pantalla estático | Solo queda un informe posterior del proceso Wallpaper. **Otros reinicios continuaron** |
| WindowServer inestable | Reducir transparencia y Reducir movimiento | Menos carga de GPU, pero hubo 3 reinicios más esa noche: 2 en Safari y 1 en la app de Claude |
| `GenericUSBXHCI` activado sin uso | Desactivado | El USB sigue funcionando sin él |
| Panics difíciles de leer | `keepsyms=1` | Los próximos panics mostrarán nombres de funciones |
| Riesgo al hibernar | `hibernatemode 0`, `standby 0`, `powernap 0` | Aplicado con batería y con cargador |
| El iPhone no podía "Confiar" | Cambiar de puerto (`HS01` → `HS04`) | Emparejado, aunque con cortes. Causa probable, no confirmada: macOS no gestiona el controlador USB-C |

## Recomendaciones

1. Usa fondo y salvapantallas estáticos.
2. Desactiva la aceleración por hardware en Chrome y en apps Electron.
3. Reproduce video con decodificación por software (IINA o VLC).
4. Si necesitas estabilidad, prueba Sequoia. **No lo he probado en este equipo.**

## Configuración

**Boot-args:** `-amfipassbeta -vi2c-force-polling -lilubetaall keepsyms=1`

**ACPI:** SSDT-ALS0, SSDT-EC, SSDT-PLUG-ALT, SSDT-PNLF, SSDT-USB-Reset, SSDT-USBX, SSDT-XOSI (con el renombrado `_OSI` → `XOSI`)

**Drivers UEFI:** apfs_aligned, HfsPlus, OpenCanopy, OpenRuntime, ResetNvramEntry

<details>
<summary><b>Kexts y versiones</b></summary>

| Kext | Versión |
|---|---|
| Lilu | 1.7.3 |
| AMFIPass | 1.4.1 |
| NootedRed | 0.8.10 |
| AppleALC | 1.9.9 |
| SimpleHDA | 1.0.2 |
| VirtualSMC, SMCBatteryManager, SMCLightSensor | 1.3.9 |
| AMDRyzenCPUPowerManagement | 0.7.2 |
| SMCAMDProcessor | 1.0.1 |
| AirPort_RTW89 (con AirPortRTW89Front) | 0.7.0 |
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

No cargan en Tahoe: AsusSMC 1.4.1 y AirPortBrcmNIC (limitados por versión), GenericUSBXHCI (desactivado).

</details>

## Usar esta EFI

> **El `config.plist` no trae números de serie válidos.** Genera los tuyos antes de usarlo.

1. Con [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS), genera datos para `MacBookPro16,2`.
2. En `PlatformInfo → Generic`, rellena `SystemSerialNumber`, `MLB`, `SystemUUID` y `ROM`.
3. Añade los [archivos que faltan](#archivos-que-faltan).
4. Copia la carpeta `EFI` a la partición EFI de un USB y prueba ahí primero.

Está hecha para el M1603QA. En otro modelo, rehaz al menos el mapa USB (`UTBMap`) y revisa el `layout-id` y el número de núcleos.

### Archivos que faltan

No incluyo estos archivos porque son de Apple o contienen código suyo. **Añádelos antes de arrancar:** el `config.plist` los necesita y sin ellos OpenCore no arrancará macOS.

| Archivo | Va en | Dónde conseguirlo |
|---|---|---|
| `HfsPlus.efi` | `EFI/OC/Drivers` | [acidanthera/OcBinaryData](https://github.com/acidanthera/OcBinaryData/tree/master/Drivers) |
| `apfs_aligned.efi` | `EFI/OC/Drivers` | [acidanthera/OcBinaryData](https://github.com/acidanthera/OcBinaryData/tree/master/Drivers) |
| `IOSkywalkFamily.kext` | `EFI/OC/Kexts` | [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher/tree/main/payloads/Kexts/Wifi): `IOSkywalkFamily-v1.2.0.zip` |
| `IO80211FamilyLegacy.kext` | `EFI/OC/Kexts` | [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher/tree/main/payloads/Kexts/Wifi): `IO80211FamilyLegacy-v1.0.0.zip` |
| `SimpleHDA.kext` | `EFI/OC/Kexts` | [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA/releases): RELEASE, 1.0.2 |

Descomprime los `.zip` y copia el `.kext` completo, sin cambiarle el nombre. `IO80211FamilyLegacy.kext` debe conservar su carpeta `PlugIns`.

## Créditos

Acidanthera, ChefKiss (NootedRed, ForgedInvariant), AMD-OSX (parches de algrey, CaseySJ, Goldfish64, laobamac, Shaneee, Visual, XLNC y Zormeister), laobamac (SimpleHDA), trulyspinach (SMCAMDProcessor), Dhinak G (AMFIPass, USBToolBox), VoodooI2C y los autores de los drivers Realtek.
