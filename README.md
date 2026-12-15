# grav-mpesa-sdk

M-Pesa for [Grav](https://github.com/venomous-maker): Safaricom's Daraja APIs, with
typed requests, readers for the callbacks, and errors that say whether money may have
moved. A port of the PHP
[kemboielvis/mpesa-sdk-php](https://packagist.org/packages/kemboielvis/mpesa-sdk-php).

```bash
grav add github.com/venomous-maker/grav-mpesa-sdk
```

```typescript
import "std"
import "grav-mpesa-sdk"
use mpesa.*

let m = new Mpesa(new MpesaConfig(key, secret, false)            // true: live
    .withShortCode("174379", passkey))

let r = m.stk().push("0712345678", 100, "ORD-1", "Order 1", "https://shop.example/mpesa/stk")
if (r.accepted()) { save(r.checkoutRequestId()) }
```

Phone numbers may be written any usual way; amounts are whole shillings. Daraja's fixed
words are enums, so a misspelt one does not compile:
`m.b2c().pay(phone, 500, "June", "", id, B2cCommand.SalaryPayment)`,
`m.qr().generate("Shop", "ORD-1", 100, QrKind.BG)`.

## Taking money

| Call | Does |
|------|------|
| `m.stk().push(phone, shillings, reference, description, callbackUrl)` | asks the customer for their PIN |
| `m.stk().query(checkoutRequestId)` | what became of it |
| `m.c2b().registerUrls(confirmation, validation)` | where paybill payments are reported |
| `m.qr().generate(merchant, reference, shillings)` | a QR code to pay |
| `m.bonga().redeem(phone, shillings, account)` | pay with Bonga points |
| `m.pull().query(from, to)` | payments a callback missed |

The config says whether customers pay a paybill (the default) or a till:

```typescript
new MpesaConfig(key, secret, true).withShortCode("600100", passkey).withTill("5555")   // Buy Goods
```

For another till, use another config. A payment to a till carries no account reference in its C2B confirmation.

## Sending money

These need an initiator, and an address for the outcome:

```typescript
let m = new Mpesa(new MpesaConfig(key, secret, true)
    .withShortCode("600200")
    .withInitiator("api", password, certificatePem)              // or .withCredential(name, encrypted)
    .withResultUrls("https://shop.example/mpesa/result"))

m.b2c().pay("0712345678", 500, "Payout", "", "PAYOUT-17")         // your id for it
m.b2b().payBill("888880", 1000, "ACC1")
m.reversal().reverse("QK12345678", 100, "Wrong amount")
m.query().status("", "PAYOUT-17")
m.query().balance()
```

**Never repeat a payout blindly.** An `MpesaException` whose `uncertain` is true means no
clear answer came: the money may have gone. Ask `m.query().status` before sending again.

```typescript
try { m.b2c().pay(phone, 500, "Payout", "", id) }
catch (e: MpesaArgumentException) { }                             // never sent: the input is wrong
catch (e: MpesaException) { if (e.uncertain) { askLater(id) } else { failed(id) } }
```

## Callbacks

```typescript
let s = StkCallback.parse(json)        // paid(), cancelled(), receipt, amount, checkoutRequestId
let c = C2bCallback.parse(json)        // transId, amount, account, payer
let r = ResultCallback.parse(json)     // successful(), transactionId, parameter("…"), balances()
```

Each is null when the JSON is something else. Safaricom signs nothing it posts: keep the
address secret, and treat a repeated callback as the same event.

## Access tokens

A token is fetched once and kept until shortly before it expires, in memory. Give `Mpesa`
a `TokenStore` (`read`, `write`, `forget`) to share it between processes.

## Tests

```bash
grav test tests/sdk.grav        # no network; needs openssl for the credential test
```

## License

MIT
