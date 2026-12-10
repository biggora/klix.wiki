# FAQ

## Which Node.js versions are supported?

Node.js 20 or newer.

## How should webhook signatures be verified?

Use `verifyWebhookPayload` with the webhook public key, or the NestJS `KlixSignatureVerifier`. Preserve the raw request body for verification.

## Is the payment-method cache enabled by default?

Yes. It is enabled for 60 seconds by default and can be configured through client options.
