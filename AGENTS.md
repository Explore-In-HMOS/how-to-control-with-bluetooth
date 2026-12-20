# HowToControlWithBluetooth

HarmonyOS smart watch codelab that drives a BLE smart lamp from the watch. The single screen requests location and Bluetooth permissions, scans with `ble.startBLEScan`, connects to the first advertised device whose name matches a target name, discovers its GATT services, and writes `1` (OPEN) or `0` (CLOSE) to a fixed characteristic. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`struct SmartLampApp`) |
| SDK | Target HarmonyOS 6.0.1(21), compatible 5.0.5(17) (`build-profile.json5`) |
| Kits | Connectivity Kit (`ble`, `constant`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit |
| Permissions | `ohos.permission.ACCESS_BLUETOOTH`, `ohos.permission.DISCOVER_BLUETOOTH`, `ohos.permission.APPROXIMATELY_LOCATION`, `ohos.permission.LOCATION`, `ohos.permission.MICROPHONE` |
| Runtime request | `APPROXIMATELY_LOCATION`, `LOCATION`, `ACCESS_BLUETOOTH` in `aboutToAppear` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Whole app: permission request, scan, GATT connect, characteristic write, UI |
| `entry/src/main/module.json5` | Device type and permissions |

## Before it runs

| Value | Where | Fill with |
|---|---|---|
| `targetDeviceName` | `Index.ets`, `'XXXXXXX'` | The advertised BLE name of your lamp |
| `serviceUuid` | `Index.ets`, `0000ff01-0000-1000-8000-00805f9b34fb` | Your lamp's GATT service UUID |
| `charUuid` | `Index.ets`, `0000ff02-0000-1000-8000-00805f9b34fb` | The writable characteristic that switches the light |

A BLE peripheral that accepts a one-byte write (`0x01` on, `0x00` off) is required; the emulator has no Bluetooth.

## How the BLE flow works

- `startDiscovery()` registers `BLEDeviceFind`, checks only `devices[0]` of each batch against `targetDeviceName`, then stops the scan and calls `connectToDevice()`.
- `connectToDevice()` creates a `GattClientDevice`, listens to `BLEConnectionStateChange` and calls `getServices()` once connected; on disconnect it removes the listener.
- `sendValue()` writes the byte with `writeCharacteristicValue(..., GattWriteType.WRITE)` and attaches a CCC descriptor (`0x2902`) with notifications off.
- Only `isScanning` and `statusLog` are `@State`; `statusText`, `isConnected` and `connectedDevice` are not shown or never updated. Errors are swallowed by empty `catch` blocks, so check hilog while debugging.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (target API 21).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a physical watch near the lamp. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- UI strings are English; keep new ones English.
- Stop the scan and close the GATT client when you add navigation away from the page.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
