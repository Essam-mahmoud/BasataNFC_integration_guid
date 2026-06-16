# Read Card

Use `NfcReadManager.startReading` in **read mode** to scan a prepaid card and receive a `PrepaidCard` model.

## API call

```swift
nfcManager.startReading(
    isGas: false,           // false = electricity, true = gas
    iswritingToCard: false,
    writtenData: nil
)
```

## User experience

1. iOS displays the system NFC sheet: *"Hold your device near the card."*
2. User holds the phone against the card (top of iPhone near the NFC antenna).
3. SDK detects the tag, selects the applet, and reads vendor-specific data.
4. Session closes and delegate receives the result.

## Delegate callback

```swift
func didReceiveCardData(data: PrepaidCard) {
    // Store for write step or send to your backend
}
```

## PrepaidCard fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | Card identifier (account / card UID) |
| `vendor` | `String` | Vendor code: `GP`, `SW`, `ES`, `MA`, `IS`, etc. |
| `generation` | `String` | Card generation: `G0`, `G1`, `G2` |
| `companyId` | `String` | Company / utility identifier |
| `data` | `String` | Encrypted card payload (Base64) — send to your backend |
| `metaData` | `String` | Card metadata (Base64) — required for write |
| `tagID` | `String` | Tag identifier when applicable |
| `code` | `Int` | Status code (typically `0` on success) |
| `name` | `String` | Reserved / vendor name |

## Example output

```swift
func didReceiveCardData(data: PrepaidCard) {
    print("Card ID: \(data.id)")
    print("Vendor: \(data.vendor)")
    print("Generation: \(data.generation)")
    print("Company ID: \(data.companyId)")
    print("Card Data: \(data.data)")
    print("Metadata: \(data.metaData)")
}
```

## Before reading

```swift
guard nfcManager.isNFCEnable() else {
    // Device has no NFC or NFC is disabled
    return
}
```

## Error handling

Read failures are delivered via:

```swift
func didFailWithError(_ error: Error) {
    if let nfcError = error as? NfcError {
        // Map error code — see Error Codes reference
    }
}
```

Common read errors:

| Error | Meaning |
|-------|---------|
| `cardNotRecognized` | Tag not detected or unsupported |
| `cardReadingFailed` | APDU or vendor library failure |
| `gtCardNotSupported` | GT vendor card not supported for app charging |
| `cardDoesNotSupportAppCharging` | N-type or unsupported card type |
| `phoneDoesNotSupportNFC` | NFC unavailable on device |

## Supported vendors (electricity)

| Code | Vendor |
|------|--------|
| `GP` | Giza Power |
| `SW` | Elsewedy |
| `ES` | ESMC (El Masria) |
| `MA` | El Masara |
| `IS` | Iskra |

## Next step

After a successful read, either display the data or pass `data` and `metaData` to your backend. To write recharge tokens back, see [Write Card](write-card.md).
