# Xcode Capabilities

Follow these steps in Xcode and the Apple Developer portal to enable NFC for your app.

## Step 1: Enable capability in Xcode

1. Select your **app target**
2. Open **Signing & Capabilities**
3. Click **+ Capability**
4. Add **Near Field Communication Tag Reading**

Xcode will:

- Add NFC formats to your entitlements file
- Register the capability with your team (if automatic signing is enabled)

## Step 2: Configure Info.plist

Complete all keys described in [Info.plist Configuration](info-plist.md):

- `NFCReaderUsageDescription`
- `com.apple.developer.nfc.readersession.formats`
- `com.apple.developer.nfc.readersession.iso7816.select-identifiers` (12 AIDs)

## Step 3: Apple Developer portal

1. Go to [developer.apple.com](https://developer.apple.com) → **Certificates, Identifiers & Profiles**
2. Select your **App ID**
3. Enable **Near Field Communication Tag Reading**
4. Save and regenerate your **Development** and **Distribution** provisioning profiles

## Step 4: Build settings reference (BasataPay sample)

The sample app uses these relevant settings:

| Setting | Value |
|---------|-------|
| `CODE_SIGN_ENTITLEMENTS` | `BasataPay/BasataPay.entitlements` |
| `INFOPLIST_KEY_NFCReaderUsageDescription` | User-facing NFC reason string |
| `IPHONEOS_DEPLOYMENT_TARGET` | 17.6 (sample); SDK minimum is 15.6 |

## Step 5: Test on device

1. Connect a physical iPhone with NFC
2. Trust the development certificate on the device
3. Run the app and trigger a read session
4. Hold an ISO 7816 prepaid card against the top of the phone

!!! warning "Provisioning errors"
    If NFC sessions fail immediately with entitlement errors, verify the App ID capability and download a fresh provisioning profile.

## Next step

→ [Quick Start integration](../integration/quick-start.md)
