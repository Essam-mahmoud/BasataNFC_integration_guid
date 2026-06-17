# Installation

BasataNFC is distributed as **XCFrameworks**. After purchasing the SDK, you will receive:

| File | Description |
|------|-------------|
| `BasataNFC.xcframework` | Main SDK — NFC read/write and merged vendor libraries |
| `ESMCIOSRAWLibrary.xcframework` | ESMC (El Masria) card support — **required** alongside BasataNFC |

You do **not** need Swift Package Manager or a separate package download. Add both `.xcframework` files directly to your Xcode project.

## Add the frameworks to your project

1. Copy `BasataNFC.xcframework` and `ESMCIOSRAWLibrary.xcframework` into your project (for example, a `Frameworks/` folder next to your `.xcodeproj`).
2. In Xcode, open your app project.
3. Drag **both** `.xcframework` files into the Project Navigator, or use **File → Add Files to "YourApp"…** and select them.
4. In the add dialog:
   - Check **Copy items if needed** (recommended).
   - Add the files to your **app target**.
5. Select your app target → **General** → **Frameworks, Libraries, and Embedded Content**.
6. Confirm both frameworks are listed:
   - `BasataNFC.xcframework`
   - `ESMCIOSRAWLibrary.xcframework`
7. Set **Embed** to **Embed & Sign** for both frameworks.

!!! warning "Both frameworks are required"
    `ESMCIOSRAWLibrary.xcframework` must be included in your project alongside `BasataNFC.xcframework`. ESMC (El Masria) card support will not work if it is missing.

## Import in Swift

```swift
import BasataNFC
```

## What is included

Vendor libraries are bundled inside the XCFrameworks — you do not add them separately:

| Previously separate library | Now included in |
|-----------------------------|-----------------|
| `GPIElectricityLib` | `BasataNFC.xcframework` |
| `ElectricityLib` | `BasataNFC.xcframework` |
| `GASEMGlib` | `BasataNFC.xcframework` |
| `ESMCIOSRAWLibrary` | `ESMCIOSRAWLibrary.xcframework` (add beside BasataNFC) |

## Next steps

After adding both frameworks:

1. [Configure Info.plist](../configuration/info-plist.md)
2. [Configure entitlements](../configuration/entitlements.md)
3. [Implement read/write](../integration/quick-start.md)
