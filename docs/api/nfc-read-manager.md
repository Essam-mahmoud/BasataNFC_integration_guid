# NfcReadManager

`NfcReadManager` is the main SDK entry point. It is a singleton that manages Core NFC tag reader sessions.

## Access

```swift
let nfcManager = NfcReadManager.shared
nfcManager.delegate = self
```

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `shared` | `NfcReadManager` | Shared singleton instance |
| `delegate` | `NFCManagerDelegate?` | Weak reference to your delegate |

## Methods

### `isNFCEnable() -> Bool`

Returns `true` if the device supports NFC tag reading (`NFCTagReaderSession.readingAvailable`).

```swift
if nfcManager.isNFCEnable() {
    // Safe to start session
}
```

### `startReading(isGas:iswritingToCard:writtenData:)`

Starts an NFC tag reader session.

```swift
public func startReading(
    isGas: Bool = false,
    iswritingToCard: Bool = false,
    writtenData: WriteToken?
)
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `isGas` | `false` | `true` for gas cards, `false` for electricity |
| `iswritingToCard` | `false` | `true` to write, `false` to read |
| `writtenData` | `nil` | Required when `iswritingToCard` is `true` |

**Read example:**

```swift
nfcManager.startReading(isGas: false, iswritingToCard: false, writtenData: nil)
```

**Write example:**

```swift
nfcManager.startReading(isGas: false, iswritingToCard: true, writtenData: writeToken)
```

## Session behaviour

- Polling option: `.iso14443` (ISO 7816 contactless cards)
- Alert message: *"Hold your device near the card."*
- Session runs until success, error, or user cancellation
- All delegate callbacks should be handled on the main thread (update UI accordingly)

## Threading

Set the delegate and call `startReading` from the main thread (typically from a view controller action). Delegate methods are invoked when the NFC session completes.

## Related

- [NFCManagerDelegate](delegate.md)
- [Models](models.md)
- [Error Codes](errors.md)
