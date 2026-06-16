# Models

## PrepaidCard

Returned by the SDK after a successful card read.

```swift
public struct PrepaidCard: Codable, Sendable {
    public let code: Int
    public let name: String
    public let vendor: String
    public let id: String
    public let data: String
    public let metaData: String
    public let generation: String
    public let companyId: String
    public let tagID: String
}
```

### Field reference

| Field | Description |
|-------|-------------|
| `code` | Result code (`0` = success) |
| `name` | Reserved name field |
| `vendor` | Two-letter vendor code (`GP`, `SW`, `ES`, `MA`, `IS`, …) |
| `id` | Unique card / account identifier |
| `data` | AES-encrypted card payload (Base64 string) |
| `metaData` | Base64 metadata buffer (tags 81/82/84) — **keep for write** |
| `generation` | `G0`, `G1`, or `G2` |
| `companyId` | Utility company identifier |
| `tagID` | NFC tag ID when available |

### Usage

```swift
func didReceiveCardData(data: PrepaidCard) {
    // Send to backend
    let payload = [
        "card_id": data.id,
        "card_data": data.data,
        "metadata": data.metaData,
        "vendor": data.vendor,
        "generation": data.generation
    ]
}
```

---

## WriteToken

Required to write recharge data to a card.

```swift
public struct WriteToken: Codable, Sendable {
    public let cardId: String
    public let cardData: String
    public let metaData: String
}
```

### Field reference

| Field | Description |
|-------|-------------|
| `cardId` | Must match the target physical card |
| `cardData` | Encrypted write payload (same format as `PrepaidCard.data`) |
| `metaData` | Metadata from read; required for verification on G1 cards |

### Initializer

```swift
let token = WriteToken(
    cardId: "123456789",
    cardData: encryptedBase64String,
    metaData: metaDataBase64String
)
```

---

## Vendor (internal enum)

The SDK detects vendor from the card APDU response:

| Raw value | Vendor |
|-----------|--------|
| `0x01` | GT |
| `0x02` | Iskra |
| `0x03` | Elsewedy |
| `0x04` | ESMC (El Masria) |
| `0x05` | El Masara |
| `0x06` | Giza Power |

Vendor string codes in `PrepaidCard.vendor`:

| String | Vendor |
|--------|--------|
| `GP` | Giza Power |
| `SW` | Elsewedy |
| `ES` | ESMC |
| `MA` | El Masara |
| `IS` | Iskra |

---

## CardGeneration

| Value | Label |
|-------|-------|
| `G0` | Generation 0 |
| `G1` | Generation 1 (extra write verification) |
| `G2` | Generation 2 |
