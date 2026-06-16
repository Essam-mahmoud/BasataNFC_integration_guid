# Entitlements

In addition to `Info.plist`, your app target needs an **entitlements** file with NFC reader session formats.

## Create or update entitlements file

1. In Xcode: **Target → Signing & Capabilities**
2. Click **+ Capability** and add **Near Field Communication Tag Reading**
3. Xcode creates or updates your `.entitlements` file

## Required content

Your entitlements file must include:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>com.apple.developer.nfc.readersession.formats</key>
    <array>
        <string>NDEF</string>
        <string>TAG</string>
    </array>
</dict>
</plist>
```

## Link entitlements to your target

In Xcode build settings, set:

```
CODE_SIGN_ENTITLEMENTS = YourApp/YourApp.entitlements
```

## Apple Developer portal

Ensure your **App ID** has **Near Field Communication Tag Reading** enabled before generating provisioning profiles. Profiles without this entitlement will fail NFC sessions at runtime.

## Relationship with Info.plist

| Location | Purpose |
|----------|---------|
| **Entitlements** | Declares NFC formats to Apple at signing time |
| **Info.plist** | Declares ISO 7816 AIDs and usage description to the system at runtime |

Both are required. See also [Info.plist](info-plist.md) and [Xcode Capabilities](xcode-capabilities.md).
