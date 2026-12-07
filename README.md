# Paymob for MyBill

Cards and mobile wallets such as JazzCash and EasyPaisa through Paymob Unified Checkout, verified by HMAC and a transaction lookup.

This is the official Paymob payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Paymob website: https://paymob.pk
- Paymob API documentation: https://developers.paymob.com/pak/checkout-api/integration-guide-and-api-reference/create-intention-payment-api

## What it does

- Signed webhook notifications

## Supported currencies

PKR

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Paymob** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Paymob credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Region | select | No |
| Secret Key | password | Yes |
| Public Key | text | Yes |
| API Key | password | Yes |
| Integration IDs | text | Yes |
| HMAC Secret | password | Yes |

- **Secret Key** — Developers > API Keys in the Paymob dashboard. Test and live keys differ.
- **API Key** — Used to look up transactions after payment.
- **Integration IDs** — Comma separated, for example 12345,67890 for card and wallet. Use the test integration IDs in test mode.
- **HMAC Secret** — Settings > Account Info in the Paymob dashboard. Verifies callbacks.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-paymob/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
