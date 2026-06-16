# Error Codes

BasataNFC defines `NfcError` for SDK-specific failures. When cast from `Error`, use the cases below to map user-facing messages in your app.

!!! info "Error descriptions"
    `NfcError` exposes numeric string codes via `localizedDescription` (e.g. `"1001"`). Map these to localized messages in your app UI.

## Error code table

| Code | Case | Typical cause |
|------|------|---------------|
| 1001 | `cardMismatch` | User presented a different card during write |
| 1002 | `somethingWentWrong` | Unexpected internal error |
| 1003 | `insertCardIntoMeter` | Card must be inserted in meter |
| 1004 | `nfcDisabled` | NFC is turned off on device |
| 1005 | `cardReadingFailed` | APDU or read/write communication failed |
| 1006 | `putCardIntoMeter` | Card must be placed in meter |
| 1007 | `connectionLost` | NFC session connection lost |
| 1008 | `cardDoesNotSupportAppCharging` | Unsupported card type (e.g. N-type) |
| 1009 | `invalidCardData` | Invalid card data format |
| 1010 | `incompleteCardData` | Incomplete read buffer |
| 1011 | `invalidCardDataRetry` | Invalid write payload; retry |
| 1012 | `cardNotRecognized` | Tag not recognized |
| 1013 | `phoneDoesNotSupportNFC` | Device has no NFC |
| 1014 | `noInternetConnection` | Reserved |
| 1015 | `putCardIntoMeterRetry` | Retry inserting card in meter |
| 1016 | `cardNeedsUpdate` | Card firmware update required |
| 1017 | `cardNotDetected` | No tag detected |
| 1018 | `cardMayBeDamaged` | Card may be physically damaged |
| 1019 | `checkNFC` | Check NFC settings |
| 1020 | `phoneDoesNotSupportNFCCharging` | Device does not support NFC charging |
| 1021 | `gtCardNotSupported` | GT vendor card not supported for app charging |

## Handling example

```swift
func didFailWithError(_ error: Error) {
    guard let nfcError = error as? NfcError else {
        showAlert("Unknown error: \(error.localizedDescription)")
        return
    }

    switch nfcError {
    case .cardNotRecognized, .cardNotDetected:
        showAlert("Could not detect card. Please try again.")
    case .phoneDoesNotSupportNFC:
        showAlert("This device does not support NFC.")
    case .gtCardNotSupported:
        showAlert("This card type is not supported.")
    case .cardDoesNotSupportAppCharging:
        showAlert("This card cannot be charged via the app.")
    default:
        showAlert("Error code: \(nfcError.localizedDescription)")
    }
}

func didFailToWriteData(error: Error) {
    if let nfcError = error as? NfcError, nfcError == .cardMismatch {
        showAlert("Please use the same card you read earlier.")
    } else {
        showAlert("Write failed. Please try again.")
    }
}
```

## Recommended user actions

| Error | Suggested action |
|-------|------------------|
| `cardMismatch` | Ask user to present the original card |
| `cardReadingFailed` | Retry; ensure card is flat against phone |
| `invalidCardDataRetry` | Re-read card or request new token from backend |
| `nfcDisabled` | Prompt user to enable NFC in Settings |
| `cardMayBeDamaged` | Suggest trying another card or service center |
