# Info.plist Configuration

Every app that reads or writes NFC cards **must** add the following keys to `Info.plist`. Without them, iOS will not allow your app to select the card applets required by BasataNFC.

## 1. NFC Reader Usage Description

Apple requires a privacy string explaining why your app uses NFC. Add this key (or set it in Xcode **Target → Info**):

| Key | Type | Example value |
|-----|------|---------------|
| `NFCReaderUsageDescription` | String | `We need NFC access to read and write your prepaid card.` |

In Xcode build settings this can also be set as:

```
INFOPLIST_KEY_NFCReaderUsageDescription = "We need NFC access to read and write your prepaid card.";
```

!!! tip
    Use a clear, user-facing message. This text appears in the system NFC permission dialog.

## 2. NFC Tag Reader Session Formats

Add the **NFC Tag Reader Session Formats** array so iOS knows your app supports tag reading:

| Key | Type | Values |
|-----|------|--------|
| `com.apple.developer.nfc.readersession.formats` | Array | `NDEF`, `TAG` |

## 3. ISO 7816 Application Identifiers (required)

This is the most important configuration for electricity and gas cards. Add **ISO7816 application identifiers for NFC tag reader session** with **all** of the identifiers below.

![Info.plist NFC configuration](../assets/info-plist-nfc-config.png)

### Xcode property list editor

In Xcode, open **Info.plist** and add:

- **Key:** `ISO7816 application identifiers for NFC tag reader session`  
  (raw key: `com.apple.developer.nfc.readersession.iso7816.select-identifiers`)
- **Type:** Array
- **Items:** 12 strings (see table below)

### Required AID values

| # | Application Identifier |
|---|------------------------|
| 0 | `A0000000030000` |
| 1 | `AE02000000000100` |
| 2 | `A000000003000000` |
| 3 | `AE0200000000030000` |
| 4 | `AE020000000003000000` |
| 5 | `AE0200000000010000` |
| 6 | `313132323333343435353636` |
| 7 | `A000000151000000` |
| 8 | `315041592E5359532E4444463031` |
| 9 | `AE0200000000000000` |
| 10 | `676173656C6563740000` |
| 11 | `676173656C656374` |

!!! danger "Do not omit any identifier"
    Missing AIDs will cause card selection to fail at runtime. Copy the full list exactly as shown.

### Raw XML (Info.plist)

You can paste this block directly into your `Info.plist`:

```xml
<key>com.apple.developer.nfc.readersession.formats</key>
<array>
    <string>NDEF</string>
    <string>TAG</string>
</array>
<key>com.apple.developer.nfc.readersession.iso7816.select-identifiers</key>
<array>
    <string>A0000000030000</string>
    <string>AE02000000000100</string>
    <string>A000000003000000</string>
    <string>AE0200000000030000</string>
    <string>AE020000000003000000</string>
    <string>AE0200000000010000</string>
    <string>313132323333343435353636</string>
    <string>A000000151000000</string>
    <string>315041592E5359532E4444463031</string>
    <string>AE0200000000000000</string>
    <string>676173656C6563740000</string>
    <string>676173656C656374</string>
</array>
```

### What each group is for

| Identifier prefix | Typical use |
|-------------------|-------------|
| `AE02…` | Electricity prepaid card applets |
| `A000000003…` | Payment / smart card systems |
| `676173656C656374…` | Gas select applet (`gaselect`) |
| Others | Vendor-specific and legacy applets |

## Checklist

- [ ] `NFCReaderUsageDescription` added with a user-facing message
- [ ] `com.apple.developer.nfc.readersession.formats` contains `NDEF` and `TAG`
- [ ] All **12** ISO 7816 application identifiers are present
- [ ] [Entitlements](entitlements.md) file configured
- [ ] NFC capability enabled in Apple Developer portal

## Next step

→ [Entitlements configuration](entitlements.md)
