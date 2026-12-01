# Secrets in TypeScript

```ts
import { secret } from "@encore.dev/sdk/config";
```

## Declare a secret

```ts
/**
 * Stripe secret API key (sk_live_... or sk_test_...). Issued in the Stripe
 * Dashboard under Developers > API keys; roll it there, then set the new value.
 */
export const stripeKey = secret("StripeKey");
```

Declare at module scope, bound to a variable, with a literal name (ENC0003, ENC0004). The JSDoc comment on the declaration is the secret's description wherever values are managed. Without a comment, pass `description`:

```ts
const webhookKey = secret("AcmeWebhookKey", {
  description: "Signing key from the Acme dashboard, Settings > Webhooks. Rotate there.",
});
```

A doc comment wins when both are present.

## Scopes

```ts
const apiKey = secret("ApiKey");                              // "service" (default): this service's own value
const signingKey = secret("SigningKey", { scope: "shared" }); // app-wide; each reading service is recorded
const sentryDsn = secret("SentryDSN", { scope: "global" });   // app-wide; every service may read it
```

A service-scoped secret must be declared inside a service directory (ENC0031). Shared and global secrets may be declared in shared code. A name has one scope across the app. Two services may each declare a service-scoped secret with the same name; they hold separate values. Options also take `tags` for policies.

## Read it

Call the secret where you use it:

```ts
const res = await fetch("https://api.stripe.com/v1/charges", {
  headers: { Authorization: `Bearer ${stripeKey()}` },
});
```

The value loads once per process; a new value takes effect when the service restarts. Locally (`encore run`, `encore test`) an unset secret reads as `""`, so guard optional integrations:

```ts
if (!stripeKey()) {
  log.warn("StripeKey is not set; payments disabled");
}
```

In every other environment, reading an unset secret throws an `Error` naming it, and a deploy with missing secrets fails.

Call a secret where it is declared or imported. Passing the `Secret` itself to a helper fails to parse (ENC0034), so pass its value: `charge(stripeKey(), amount)`. The types `Secret<"StripeKey">` and `AnySecret` (from `@encore.dev/sdk/config`) are for declarations such as config fields.

## Local and test values

`secrets.user.toml` (gitignored, at the app root) holds local values; `secrets.test.toml` (committed) holds test placeholders. Service-scoped secrets go in the service's table, shared and global ones in `[shared]`:

```toml
[shared]
SigningKey = "local-signing-key"

[billing]
StripeKey = "sk_test_123"
```

`encore secret set billing.StripeKey` writes the `[billing]` entry, reading the value from stdin.

Override a value for one test:

```ts
import { setSecret } from "@encore.dev/sdk/testing";

setSecret(stripeKey, "sk_test_override"); // this test only
```

## Secrets in config

A config field typed `Secret<"Name">` reads a secret declared in the same scope as the config (see `encore-config`).

## Gotchas

- Call the secret inside the function that needs it, not at module load. A module-level `const key = stripeKey()` runs before tests can override it and throws at import in a deployed environment where it's unset.
- Don't log the value or put it in error messages, span attributes, or Request Context fields with `trace: true`.
- `String(stripeKey)` prints `Secret<StripeKey>(*********)`, not the value. Call it: `stripeKey()`.
- Secrets don't appear in `process.env` on their own. For a library that only reads an environment variable, put `STRIPE_API_KEY=${secret:StripeKey}` in the `.env` file beside the service's manifest; Encore substitutes the value at startup, and the secret must still be declared with `secret()`.
