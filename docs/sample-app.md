# Sample App (BasataPay)

The **BasataPay** project in this repository is a minimal reference integration. It demonstrates NFC read and write using BasataNFC with **no network/API calls**.

## Project structure

```
BasataPay/
├── BasataPay/
│   ├── ViewController.swift      # SDK integration
│   ├── Info.plist                # NFC AIDs + formats
│   ├── BasataPay.entitlements    # NFC capability
│   └── Base.lproj/Main.storyboard
├── Frameworks/
│   ├── BasataNFC.xcframework
│   └── ESMCIOSRAWLibrary.xcframework
└── docs/                         # This documentation
```

## What the sample does

| Button | Action |
|--------|--------|
| **Read Card** | Starts NFC read session, prints `PrepaidCard` to console |
| **Write Card** | Writes last read data back to the same card |

## Key integration file

`ViewController.swift`:

```swift
import UIKit
import BasataNFC

class ViewController: UIViewController {

    private let nfcManager = NfcReadManager.shared
    private var cardData: PrepaidCard?

    override func viewDidLoad() {
        super.viewDidLoad()
        nfcManager.delegate = self
    }

    @IBAction func readCardTapped(_ sender: UIButton) {
        guard nfcManager.isNFCEnable() else { return }
        nfcManager.startReading(isGas: false, iswritingToCard: false, writtenData: nil)
    }

    @IBAction func writeCardTapped(_ sender: UIButton) {
        guard let card = cardData else { return }
        guard nfcManager.isNFCEnable() else { return }

        let writeToken = WriteToken(
            cardId: card.id,
            cardData: card.data,
            metaData: card.metaData
        )
        nfcManager.startReading(isGas: false, iswritingToCard: true, writtenData: writeToken)
    }
}

extension ViewController: NFCManagerDelegate {
    func didReceiveCardData(data: PrepaidCard) {
        cardData = data
        print("Card ID: \(data.id)")
        print("Data: \(data.data)")
    }

    func didWriteDataSuccessfully() {
        print("Write succeeded")
    }

    func didFailToWriteData(error: Error) {
        print("Write error: \(error)")
    }

    func didFailWithError(_ error: Error) {
        print("NFC error: \(error)")
    }
}
```

## Configuration used by the sample

### Info.plist

- `NFCReaderUsageDescription`
- `com.apple.developer.nfc.readersession.formats` → `NDEF`, `TAG`
- `com.apple.developer.nfc.readersession.iso7816.select-identifiers` → 12 AIDs

See [Info.plist Configuration](configuration/info-plist.md).

### Entitlements

`BasataPay.entitlements` includes NFC reader session formats.

### Framework dependencies

The sample links both XCFrameworks directly in the app target:

- `BasataNFC.xcframework`
- `ESMCIOSRAWLibrary.xcframework`

See [Installation](getting-started/installation.md) for how to add them to your own project.

## Running the sample

1. Open `BasataPay.xcodeproj` in Xcode
2. Connect a physical iPhone with NFC
3. Select your development team for signing
4. Build and run
5. Tap **Read Card**, hold a prepaid card to the phone
6. Check Xcode console for printed card data
7. Tap **Write Card** to write back (same card)

## Extending for production

In a production app you would typically:

1. Read card → send `PrepaidCard.data` and `metaData` to **your backend**
2. Backend processes payment and returns write payload
3. Build `WriteToken` from backend response
4. Write to card using `startReading(iswritingToCard: true, …)`

The SDK handles NFC only; payment and business logic remain in your application and server.
