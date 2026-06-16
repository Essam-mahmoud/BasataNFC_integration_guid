# Write Card

Use `NfcReadManager.startReading` in **write mode** to write recharge data back to a prepaid card.

## Prerequisites

1. A successful **read** that produced a `PrepaidCard`, **or**
2. A `WriteToken` built from your backend response (must include valid `cardId`, `cardData`, and `metaData`)

## API call

```swift
let writeToken = WriteToken(
    cardId: card.id,
    cardData: card.data,
    metaData: card.metaData
)

nfcManager.startReading(
    isGas: false,
    iswritingToCard: true,
    writtenData: writeToken
)
```

## WriteToken fields

| Field | Type | Description |
|-------|------|-------------|
| `cardId` | `String` | Must match the physical card being written |
| `cardData` | `String` | Encrypted payload to write (from read or backend) |
| `metaData` | `String` | Metadata from read (required for G1 cards and verification) |

!!! warning "Card mismatch"
    If the user presents a different card than `cardId`, the SDK returns `NfcError.cardMismatch`. Always prompt the user to use the **same card** they read earlier.

## Delegate callbacks

### Success

```swift
func didWriteDataSuccessfully() {
    print("Card recharge written successfully")
}
```

### Failure

```swift
func didFailToWriteData(error: Error) {
    print("Write failed: \(error)")
}
```

General NFC errors during write may also arrive on:

```swift
func didFailWithError(_ error: Error)
```

## Write flow by vendor

The SDK automatically routes write commands based on the detected vendor:

| Vendor | Write path |
|--------|------------|
| Giza Power | `GPIElectricityLib` |
| Elsewedy | `ElectricityLib` |
| ESMC | `ESMCIOSRAWLibrary` |
| El Masara | Built-in reader |
| Iskra | Built-in reader |
| GT | Select applet then vendor write |

For **G1 generation** cards, the SDK performs an additional verification step using `metaData` (RS + MAC tags) after writing.

## Decryption

The SDK decrypts `cardData` internally before writing to the card. Pass the same encrypted string you received from `PrepaidCard.data` or your backend — do not decrypt it in your app unless instructed by Basata.

## Example (BasataPay sample)

```swift
@IBAction func writeCardTapped(_ sender: UIButton) {
    guard let card = cardData else {
        print("Please read card first")
        return
    }

    guard nfcManager.isNFCEnable() else { return }

    let writeToken = WriteToken(
        cardId: card.id,
        cardData: card.data,
        metaData: card.metaData
    )

    nfcManager.startReading(isGas: false, iswritingToCard: true, writtenData: writeToken)
}
```

## Common write errors

| Error | Meaning |
|-------|---------|
| `cardMismatch` | Wrong physical card presented |
| `invalidCardDataRetry` | Invalid or corrupted write payload |
| `cardMayBeDamaged` | Card communication failure |
| `cardReadingFailed` | Write APDU failed |

See the full list in [Error Codes](../api/errors.md).
