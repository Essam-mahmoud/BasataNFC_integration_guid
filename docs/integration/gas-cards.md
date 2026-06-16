# Gas Cards

BasataNFC supports **gas prepaid cards** in addition to electricity cards. Use the `isGas` parameter to switch behaviour.

## Read gas card

```swift
nfcManager.startReading(
    isGas: true,
    iswritingToCard: false,
    writtenData: nil
)
```

The SDK selects the gas applet (`gaselect`) and reads card data via `GASEMGlib`.

## Write gas card

```swift
let writeToken = WriteToken(
    cardId: card.id,        // Must match card on read
    cardData: responseData, // From your backend
    metaData: card.metaData
)

nfcManager.startReading(
    isGas: true,
    iswritingToCard: true,
    writtenData: writeToken
)
```

!!! note "Card ID validation"
    For gas writes, the SDK compares `writeToken.cardId` with the card identifier read from the tag. They must match exactly.

## Gas-specific Info.plist AIDs

The following identifiers in [Info.plist](../configuration/info-plist.md) are used for gas:

| AID | Description |
|-----|-------------|
| `676173656C6563740000` | Gas select applet (padded) |
| `676173656C656374` | Gas select applet |

Ensure both are included in your ISO 7816 identifiers array.

## PrepaidCard for gas

Gas read responses populate `PrepaidCard` with:

- `id` — card identifier from gas library
- `vendor` — company code from card
- `data` — card buffer (Base64 for electricity-style flow; raw buffer for gas)
- `metaData` — may be empty for gas reads

## Error handling

Same delegate methods apply:

- `didReceiveCardData(data:)` — successful read
- `didWriteDataSuccessfully()` — successful write
- `didFailToWriteData(error:)` — write failure (e.g. `cardMismatch`)
- `didFailWithError(_:)` — general NFC errors

## Electricity vs gas summary

| Parameter | Electricity | Gas |
|-----------|-------------|-----|
| `isGas` | `false` | `true` |
| Applet | `AE02…` electricity | `gaselect` |
| Library | Vendor-specific electricity libs | `GASEMGlib` |
