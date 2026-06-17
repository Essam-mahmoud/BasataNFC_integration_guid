# Quick Start

This guide walks through the minimum code needed to read and write a card using BasataNFC.

## 1. Import and set up the manager

```swift
import UIKit
import BasataNFC

class CardViewController: UIViewController {

    private let nfcManager = NfcReadManager.shared
    private var cardData: PrepaidCard?

    override func viewDidLoad() {
        super.viewDidLoad()
        nfcManager.delegate = self
    }
}
```

## 2. Check NFC availability

Always check before starting a session:

```swift
guard nfcManager.isNFCEnable() else {
    print("NFC is not available on this device")
    return
}
```

## 3. Read a card

```swift
func readCard() {
    guard nfcManager.isNFCEnable() else { return }

    nfcManager.startReading(
        isGas: false,
        iswritingToCard: false,
        writtenData: nil
    )
}
```

When the read succeeds, you receive a `PrepaidCard` in the delegate:

```swift
extension CardViewController: NFCManagerDelegate {
    func didReceiveCardData(data: PrepaidCard) {
        cardData = data
        print("Card ID: \(data.id)")
        print("Vendor: \(data.vendor)")
        print("Data: \(data.data)")
        print("Metadata: \(data.metaData)")
    }

    func didWriteDataSuccessfully() {
        print("Write succeeded")
    }

    func didFailToWriteData(error: Error) {
        print("Write failed: \(error)")
    }

    func didFailWithError(_ error: Error) {
        print("NFC error: \(error)")
    }
}
```

## 4. Write to a card

Use the data from a previous read (or from your backend after recharge):

```swift
func writeCard() {
    guard let card = cardData else { return }
    guard nfcManager.isNFCEnable() else { return }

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
}
```

!!! note "Same physical card"
    For electricity cards, the user must present the **same card** that was read. The SDK validates card identity during write.

## 5. Complete flow

```mermaid
sequenceDiagram
    participant App
    participant SDK as NfcReadManager
    participant Card

    App->>SDK: startReading(iswritingToCard: false)
    SDK->>Card: ISO 7816 read
    Card-->>SDK: Raw card data
    SDK-->>App: didReceiveCardData(PrepaidCard)

    Note over App: Process recharge (your backend)

    App->>SDK: startReading(iswritingToCard: true, WriteToken)
    SDK->>Card: ISO 7816 write
    Card-->>SDK: Success
    SDK-->>App: didWriteDataSuccessfully()
```

## Prerequisites checklist

Before running this code:

- [ ] `BasataNFC.xcframework` and `ESMCIOSRAWLibrary.xcframework` added to app target
- [ ] [Info.plist](../configuration/info-plist.md) configured with all 12 AIDs
- [ ] [Entitlements](../configuration/entitlements.md) include NFC formats
- [ ] Testing on a **physical iPhone**

## See also

- [Read Card](read-card.md) — detailed read behaviour
- [Write Card](write-card.md) — detailed write behaviour
- [Sample App](../sample-app.md) — full BasataPay reference implementation
