# Overview

**BasataNFC** is an iOS XCFramework SDK that wraps Core NFC and vendor-specific card libraries to read and write prepaid smart cards used in Egypt (electricity and gas). Integration requires adding `BasataNFC.xcframework` and `ESMCIOSRAWLibrary.xcframework` to your Xcode project.

## Architecture

Your app integrates with a single entry point:

| Component | Role |
|-----------|------|
| `NfcReadManager` | Singleton that manages NFC sessions |
| `NFCManagerDelegate` | Callback protocol for read/write results |
| `PrepaidCard` | Model returned after a successful read |
| `WriteToken` | Model required to write data back to a card |

The SDK handles:

- ISO 7816 APDU communication
- Vendor detection (Giza Power, Elsewedy, ESMC, El Masara, Iskra)
- Card data encryption/decryption
- Gas card applet selection

Your app is responsible for:

- UI and user flow
- Storing or sending card data to your backend (if needed)
- Apple Developer NFC capability and provisioning

## Typical use case

1. User taps **Read Card** in your app.
2. SDK opens an NFC session; user holds the phone near the card.
3. `didReceiveCardData(data:)` returns a `PrepaidCard` with encrypted card payload and metadata.
4. Your backend processes the recharge (outside the SDK).
5. User taps **Write Card**; your app passes a `WriteToken` with the response payload.
6. SDK writes to the card and calls `didWriteDataSuccessfully()`.

## Sample project

The **BasataPay** sample app in this repository demonstrates a minimal read/write integration without network calls. See [Sample App](../sample-app.md).
