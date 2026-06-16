# NFCManagerDelegate

Implement this protocol to receive read/write results from `NfcReadManager`.

```swift
public protocol NFCManagerDelegate: AnyObject {
    func didReceiveCardData(data: PrepaidCard)
    func didWriteDataSuccessfully()
    func didFailToWriteData(error: Error)
    func didFailWithError(_ error: Error)
}
```

## Setup

```swift
class MyViewController: UIViewController {
    private let nfcManager = NfcReadManager.shared

    override func viewDidLoad() {
        super.viewDidLoad()
        nfcManager.delegate = self
    }
}

extension MyViewController: NFCManagerDelegate {
    // Implement all four methods
}
```

!!! note "Weak delegate"
    `delegate` is a weak reference. Keep your view controller (or coordinator) alive for the duration of the NFC session.

## Callback reference

### `didReceiveCardData(data:)`

Called when a **read** completes successfully.

```swift
func didReceiveCardData(data: PrepaidCard) {
    // Store card data, update UI, send to backend
}
```

---

### `didWriteDataSuccessfully()`

Called when a **write** completes successfully.

```swift
func didWriteDataSuccessfully() {
    // Show success message, navigate to confirmation screen
}
```

---

### `didFailToWriteData(error:)`

Called when a **write** fails (card mismatch, invalid data, damaged card, etc.).

```swift
func didFailToWriteData(error: Error) {
    // Show retry prompt; ask user to use same card
}
```

---

### `didFailWithError(_:)`

Called for general NFC failures during read or write (unsupported card, session invalidated, NFC unavailable, etc.).

```swift
func didFailWithError(_ error: Error) {
    if let nfcError = error as? NfcError {
        // Handle using error code — see Error Codes
    }
}
```

## Callback matrix

| Event | Callback |
|-------|----------|
| Read success | `didReceiveCardData` |
| Read failure | `didFailWithError` |
| Write success | `didWriteDataSuccessfully` |
| Write failure | `didFailToWriteData` or `didFailWithError` |
| User cancels NFC sheet | `didFailWithError` |

## Full example

```swift
extension ViewController: NFCManagerDelegate {
    func didReceiveCardData(data: PrepaidCard) {
        cardData = data
        print("Read OK — ID: \(data.id)")
    }

    func didWriteDataSuccessfully() {
        print("Write OK")
    }

    func didFailToWriteData(error: Error) {
        print("Write error: \(error)")
    }

    func didFailWithError(_ error: Error) {
        print("NFC error: \(error)")
    }
}
```
