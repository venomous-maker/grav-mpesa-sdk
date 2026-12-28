# grav-mpesa-sdk

M-Pesa for [Grav](https://github.com/venomous-maker): Safaricom's Daraja APIs. A translation
of the PHP [kemboielvis/mpesa-sdk-php](https://packagist.org/packages/kemboielvis/mpesa-sdk-php):
the same services, setters and calls.

```bash
grav add github.com/venomous-maker/grav-mpesa-sdk
```

Needs Grav 1.24.0-beta.8 or later.

```typescript
import "std"
import "grav-mpesa-sdk"
use mpesa.*

let mpesa = new Mpesa(key, secret, "sandbox")                     // or "live"
    .setBusinessCode("174379")
    .setPassKey(passkey)

let stk = mpesa.stk()
    .setAmount(100)                                               // whole shillings
    .setPhoneNumber("0712345678")
    .setCallbackUrl("https://shop.example/mpesa/stk")
    .setAccountReference("ORD-1")
    .push()
stk.getCheckoutRequestId()
stk.query().getResponse().text("ResultCode")
```

Customers pay the paybill unless the config says a till:

```typescript
mpesa.setTransactionType(TransactionType.CustomerBuyGoodsOnline).setPartyB("5555")
```

`stk().setTransactionType(…).setPartyB(…)` changes one push. A payment to a till carries no
account reference in its C2B confirmation.

## Services

| Service | Ends with |
|---------|-----------|
| `stk()` | `push()`, `query(id)` |
| `customerToBusiness()` | `registerUrl()`, `simulate(phone, amount)` |
| `businessToCustomer()` | `paymentRequest()` |
| `businessToPochi()` | `pay()` |
| `businessPayBill()`, `businessBuyGoods()` | `pay()` |
| `b2cAccountTopUp()` | `topUp()` |
| `b2bExpressCheckout()` | `push()` |
| `taxRemittance()` | `remit()` |
| `reversal()` | `reverse()` |
| `transactionStatus()` | `checkTransactionStatus()` |
| `accountBalance()` | `accountBalance()` |
| `dynamicQr()` | `generate()`, then `getQrCode()`, `getQrCodeDataUri()`, `saveQrCode(path)` |
| `pullTransactions()` | `register()`, `query()`, then `getTransactions()` |
| `lipaNaBonga()` | `redeem()`, `calculatePoints(n)` |
| `b2cHakikisha()` | `lookup()`, then `getCustomerName()` |
| `mobileNumberValidation()` | `validate()`, then `isMatch()` |
| `ageOnNetwork()` | `check(phone)` |
| `mobileDataBundles()` | `fetchOffers(phone)`, `purchase()`, `checkStatus(id)` |
| `iotSim()` | `getAllSims()`, `activateSim(msisdn)`, `sendMessage(msisdn, text)`, … |

Each returns itself: `getResponse()` is Daraja's answer, `accepted()` says it took the request.
Daraja's fixed words are enums: `B2cCommand.SalaryPayment`, `ResponseType.Cancelled`,
`TrxCode.BG`, `IdentifierType.Till`, `IdType.Passport`, `PaymentMode.Mpesa`.

## Sending money

```typescript
mpesa.getConfig()
    .setSecurityCredential(initiatorPassword, certificate)        // PEM text or a path; or
    // .overrideSecurityCredential(encrypted)                        the portal's, already encrypted
    .setResultUrl("https://shop.example/mpesa/result")
    .setQueueTimeoutUrl("https://shop.example/mpesa/timeout")

mpesa.businessToCustomer().setInitiatorName("api").setCommandId(B2cCommand.BusinessPayment)
    .setAmount(500).setPhoneNumber("0712345678").setRemarks("Payout")
    .setOriginatorConversationId("PAYOUT-17")                     // your id for it
    .paymentRequest()
```

**Never repeat a payout blindly.** An `MpesaException` whose `uncertain` is true means no
clear answer came: the money may have gone. Ask `transactionStatus()` before sending again
(`setOriginatorConversationId` finds it without a receipt). An `MpesaArgumentException` means
nothing was sent.

## Different from the PHP SDK

- Certificates of the API are always verified; there is no `setVerifySsl`.
- `setStoreFile` also takes a folder, and a token that cannot be saved does not stop a payment.
- Set values with the setters: `paymentRequest()`, `reverse()` and the like take no arguments.
- Added: `setOriginatorConversationId` on `businessToCustomer()` (which then uses version 3 of
  the API) and `transactionStatus()`, `setAmount` on `reversal()`, `uncertain`, the callback
  readers, and the transaction type and receiving party in the config.

## Callbacks

```typescript
let s = StkCallback.parse(json)        // paid(), cancelled(), receipt, amount, checkoutRequestId
let c = C2bCallback.parse(json)        // transId, amount, account, payer
let r = ResultCallback.parse(json)     // successful(), transactionId, parameter("…"), balances()
```

Each is null when the JSON is something else. Safaricom signs nothing it posts: keep the
address secret, and treat a repeated callback as the same event.

## Access tokens

A token is kept in a file until a minute before it expires, so every process on the machine
shares it and only one fetches it. The file is in the temporary folder unless you say
otherwise, and only its owner can read it:

```typescript
mpesa.setStoreFile("storage/framework/")            // a folder: a file there for each pair of credentials
mpesa.setStoreFile("/run/shop/mpesa.json")          // a file: for one pair of credentials only
mpesa.getResolvedStoreFilePath()
mpesa.clearTokenCache()
```

If the file cannot be written a token is fetched for each request; payments still go through.

## Tests

```bash
grav test tests/sdk.grav        # fakes and a server on this machine; needs openssl for the credential test
```

## License

MIT
