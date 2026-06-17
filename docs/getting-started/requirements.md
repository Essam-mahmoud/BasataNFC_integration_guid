# Requirements

## Platform

| Requirement | Value |
|-------------|-------|
| **Minimum iOS** | 15.6 (BasataNFC.xcframework); recommend **iOS 17+** for latest Xcode |
| **Language** | Swift 5.9+ |
| **Xcode** | 15 or later |
| **Device** | Physical iPhone with NFC (NFC does **not** work in Simulator) |

## Apple Developer

You must have:

1. An **Apple Developer Program** membership
2. **Near Field Communication Tag Reading** capability enabled for your App ID
3. A provisioning profile that includes the NFC entitlement

!!! warning "Real device required"
    NFC tag reading only works on a physical iPhone. You cannot test card read/write in the iOS Simulator.

## Supported card types

### Electricity (ISO 7816)

| Vendor code | Vendor |
|-------------|--------|
| `GP` | Giza Power |
| `SW` | Elsewedy |
| `ES` | ESMC (El Masria) |
| `MA` | El Masara |
| `IS` | Iskra |

!!! note "GT cards"
    GT vendor cards are currently **not supported** for app charging. The SDK returns `NfcError.gtCardNotSupported`.

### Gas

Set `isGas: true` when calling `startReading` for gas prepaid cards. See [Gas Cards](../integration/gas-cards.md).

## Permissions

Your app must declare:

- `NFCReaderUsageDescription` — shown when the system asks the user for NFC access
- ISO 7816 application identifiers in `Info.plist` — required to select card applets
- NFC reader session formats in entitlements — `NDEF` and `TAG`

See [Configuration](../configuration/info-plist.md) for the full list of required keys.
