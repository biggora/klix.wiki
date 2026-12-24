# API Reference

> Reviewed 2026-12-24 against @biggora/klix 1.0.8.

`createKlixClient(options)` returns a client with `balance`, `billing`, `billingTemplates`, `clients`, `companyStatements`, `paymentMethods`, `payoutMethods`, `publicKey`, `purchases`, and `webhooks` resources.

Required options are `apiKey` and `brandId`. Optional options include `baseUrl`, `timeoutMs` (default `30000`), `fetch` (defaults to `globalThis.fetch`), `enablePaymentMethodsCache` (default `true`), and `paymentMethodsCacheTtlMs` (default `60000`).

See the README [API Reference](https://github.com/biggora/klix#api-reference) and [callback/webhook verification](https://github.com/biggora/klix#callback-and-webhook-verification) for method examples.
