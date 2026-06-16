# Installation

BasataNFC is distributed as a **Swift Package**. After purchasing the SDK, you will receive access to the package (local path, private Git repository, or binary distribution as agreed with Basata).

## Option 1: Local Swift Package (development / sample)

Used in the BasataPay sample app:

1. Place the `BasataNFC` folder next to your Xcode project (or at a known path).
2. In Xcode, open your project → **File → Add Package Dependencies…**
3. Click **Add Local…** and select the `BasataNFC` directory.
4. Add the **BasataNFC** product to your app target.

Your `project.pbxproj` will reference:

```
relativePath = ../BasataNFC;
```

## Option 2: Remote Git repository (production)

1. In Xcode: **File → Add Package Dependencies…**
2. Enter the private Git URL provided by Basata.
3. Select the version or branch specified in your license agreement.
4. Add **BasataNFC** to your app target.

## Option 3: Manual Package.swift

If you use a workspace with `Package.swift`:

```swift
dependencies: [
    .package(path: "../BasataNFC")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: ["BasataNFC"]
    )
]
```

## Import in Swift

```swift
import BasataNFC
```

## Package contents

The SDK bundles these binary frameworks (included automatically):

| Framework | Purpose |
|-----------|---------|
| `GPIElectricityLib` | Giza Power electricity cards |
| `ElectricityLib` | Elsewedy electricity cards |
| `ESMCIOSRAWLibrary` | ESMC (El Masria) cards |
| `GASEMGlib` | Gas prepaid cards |

## Next steps

After adding the package:

1. [Configure Info.plist](../configuration/info-plist.md)
2. [Configure entitlements](../configuration/entitlements.md)
3. [Implement read/write](../integration/quick-start.md)
