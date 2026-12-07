# Paymob integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `paymob`
- Class: `Modules\PaymentGateways\Paymob\PaymobGateway`
- Installed path: `modules/payment-gateways/paymob/PaymobGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `region` (select) — Region
- `secret_key` (password), required — Secret Key. Developers > API Keys in the Paymob dashboard. Test and live keys differ.
- `public_key` (text), required — Public Key
- `api_key` (password), required — API Key. Used to look up transactions after payment.
- `integration_ids` (text), required — Integration IDs. Comma separated, for example 12345,67890 for card and wallet. Use the test integration IDs in test mode.
- `hmac_secret` (password), required — HMAC Secret. Settings > Account Info in the Paymob dashboard. Verifies callbacks.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
