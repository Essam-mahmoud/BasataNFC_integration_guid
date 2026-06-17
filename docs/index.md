# BasataNFC SDK Integration Guide

Welcome to the **BasataNFC** iOS SDK integration guide. This documentation explains how to add the SDK to your app, configure Apple NFC permissions, and read from or write to prepaid electricity and gas smart cards.

## What the SDK provides

- **NFC card reading** — read prepaid electricity card data via ISO 7816
- **NFC card writing** — write recharge tokens back to the same card
- **Multi-vendor support** — Giza Power, Elsewedy, ESMC (El Masria), El Masara, Iskra, and gas cards
- **Delegate-based callbacks** — receive card data and write results asynchronously

## Quick links

| Step | Documentation |
|------|---------------|
| 1. Add `BasataNFC.xcframework` + `ESMCIOSRAWLibrary.xcframework` | [Installation](getting-started/installation.md) |
| 2. Configure `Info.plist` | [Info.plist](configuration/info-plist.md) |
| 3. Enable entitlements | [Entitlements](configuration/entitlements.md) |
| 4. Implement read/write | [Quick Start](integration/quick-start.md) |
| 5. Reference sample app | [Sample App](sample-app.md) |

## Support

For SDK licensing, distribution access, or technical support, contact your Basata account representative.
