# Changelog

Every release of grav-mpesa-sdk, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.10.0 (2026-12-29)

- **The security credential is encrypted by OpenSSL**, through std's `CryptoKey`, in place of
  code of the SDK's own that read the certificate and did the RSA. What `setCertificate`
  takes is the same: a certificate or a public key, as PEM text or a file's path.
- The errors for a certificate say more: that its key is not an RSA one, or why it cannot be read.
- Removed `RsaPublicKey`, `DerReader` and `DerElement`, which only that code used: std's
  `CryptoKey.fromCertificate(pem)` and `encrypt(data, "pkcs1")` do it.
- Needs grav 1.25.0 or later.

## 0.9.0 (2026-12-29)

- **Redirects are no longer followed** when signing in or calling an API. A redirect would
  have sent the consumer key and secret, or a payment with its security credential, to
  another address (a 307 resends the body), or turned a payout into a GET (a 302). A
  redirect now ends the call as an `MpesaException` with its status (`307`), and nothing is
  sent to its target.
- Needs grav 1.24.0 or later: the fixed values (`KRA_SHORTCODE`, `MIN_AMOUNT`, ...)
  are `static const`. They are read as before.
- Tests: the SDK over real connections, to a server on this machine (signing in, a refused
  token replaced once, a payout that times out sent once and reported `uncertain`); a
  request that no fake answers is refused, so no test can reach Safaricom.

## 0.8.0 (2026-12-24)

### Changed

- No inline C: the token file is locked, replaced and checked with std's `FileLock`,
  `File.replace` and `File.isOwned`, so the SDK is plain Grav. It needs Grav 1.21.7 or
  later, which brings them.
  Behaviour is the same: one process fetches the token, the file is its owner's alone
  and replaced whole, and a link or another user's file in its place is not trusted.

## 0.7.1 (2026-12-15)

### Fixed

- The helpers `Codes` and `Check` are `MpesaCodes` and `MpesaCheck`: the old names hid
  classes of the same name in the programs that use the SDK.

## 0.7.0 (2026-12-15)

### Breaking changes

- Access tokens are kept in a file, as in the PHP SDK, shared by every process:
  `setStoreFile`, `getResolvedStoreFilePath`. `TokenStore` and `MemoryTokenStore` are gone.

### Fixed

- A request that timed out could be sent twice over a reused connection
  (apogee-http-client 0.3.1).

### Performance

- One token is fetched however many objects, threads and processes ask at once. Before,
  each `Mpesa` object fetched its own.
- A refused token is dropped only if nobody has replaced it yet, so that requests refused
  together fetch one new token between them.

## 0.6.0 (2026-12-15)

### Breaking changes

- The SDK is now a translation of `kemboielvis/mpesa-sdk-php` rather than an API of its
  own: the same services (`businessToCustomer()`, `lipaNaBonga()`, …), setters and calls.
  See the README for the list, and for what still differs.

### Fixed

- Bonga: points are sent as `bongaPoints`, and success is read from the answer's header.
  A redemption that worked looked refused.
- Data bundles: offers and status are asked with GET.

### Added

- `saveQrCode`, `getCustomerName`, `isMatch`, `getOffers`, `getSims` and the other readers
  of answers.

## 0.5.0 (2026-12-15)

### Breaking changes

- The parameter `shillings` is `amount` everywhere, as Daraja calls it. Only calls that
  name the argument change. It is still in whole shillings.

## 0.4.0 (2026-12-15)

### Breaking changes

- `stk().push` no longer takes a till: `MpesaConfig.withTill` says it, in one place.

## 0.3.0 (2026-12-15)

### Added

- `MpesaConfig.withTill(till)`: the config says whether customers pay a paybill or a
  till (`transactionType`), so a push need not. A till given to `stk().push` still wins.

## 0.2.0 (2026-12-15)

### Breaking changes

- Daraja's fixed words are enums instead of strings: `B2cCommand` (`b2c().pay`),
  `TransactionType` (`c2b().simulate`), `ResponseType` (`c2b().registerUrls`),
  `QrKind` (`qr().generate`) and `PartyType` (`reversal().reverse`). Calls that
  leave these arguments out do not change.

## 0.1.0 (2026-12-15)

The first release: Safaricom's Daraja APIs for Grav, ported from the PHP
`kemboielvis/mpesa-sdk-php`.

- Taking money: STK push and its query, C2B (register, simulate), QR codes,
  Bonga points, and the pull API.
- Sending money: B2C (v3, with your own id for each payout), Pochi, B2B
  (paybill, till, B2C top-up, tax, express checkout) and reversals.
- Transaction status, account balance, customer checks, bundles and IoT SIMs.
- Readers for what Safaricom posts back: STK, C2B and result callbacks.
- `MpesaException.uncertain` says when a payout may have gone through although no
  answer came, so that it is asked about and not sent twice.
