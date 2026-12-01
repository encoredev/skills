# Config in TypeScript

```ts
import { config, Duration, type Int, type Min, type Max } from "@encore.dev/sdk/config";
```

## Declare a config

```ts
// orders/settings.ts
import { config, type Duration, type Int, type Max, type Min } from "@encore.dev/sdk/config";

export interface Checkout {
  /** Most items one order may hold. */
  maxItems: number & Int & Min<1> & Max<500>;
  currencies?: string[];
  paymentTimeout: Duration;
}

export const checkout = config<Checkout>("checkout");
```

```toml
# orders/checkout.config.toml (beside the service's encore.service.json)
maxItems = 100
paymentTimeout = "2m"
currencies = ["USD", "EUR"]
```

- Declare it as a module-level `export const`, with a literal name and the type argument. Encore derives a JSON Schema from the type and validates every file against it.
- `scope: "shared"` or `"global"` (literal) makes it app-wide; its files then sit beside `encore.app.json`. A service-scoped config must be declared in a service (ENC0039). Options also take `tags`.

## Supported types

- `string`, `number`, `boolean`; string and number literal unions (`"light" | "dark"`).
- Optional (`?`) and nullable (`T | null`) fields.
- Arrays and `Record<string, T>`.
- Nested interfaces, type aliases, discriminated unions with a literal tag (`{ kind: "stripe"; ... } | { kind: "adyen"; ... }`).
- `Duration`, written in files as `"30s"`, `"250ms"`, `"1h30m"`. Read `.milliseconds`, `.seconds`, or `.toString()`.
- `Secret<"Name">` fields (below).

Constraints are intersection types: `Int`, `Min<N>`, `Max<N>` on numbers; `MinLen<N>`, `MaxLen<N>`, `Pattern<"regex">` on strings; `MinItems<N>`, `MaxItems<N>` on arrays. They validate files only; at runtime fields are plain values.

Types must be interfaces or aliases defined in the app. Classes, `Date`, `bigint`, `any`, tuples, functions, non-discriminated unions, `Map`, and types imported from packages are rejected (ENC0040). Write timestamps as strings and parse them.

## Read it

Call the config where you use it, once per operation for a consistent snapshot:

```ts
import { checkout } from "./settings";

export function validateCart(items: string[]) {
  const settings = checkout();
  if (items.length > settings.maxItems) {
    throw new Error(`at most ${settings.maxItems} items per order`);
  }
  setTimeout(cancelPayment, settings.paymentTimeout.milliseconds);
}
```

Under `encore run`, editing a config file updates running services without a restart, so don't cache the value at module load. React to changes:

```ts
const stop = checkout.onChange((next) => {
  pool.resize(next.maxItems);
}); // rapid changes coalesce; listeners don't keep the process alive
```

## Secrets in config

```ts
import { config, secret, type Secret } from "@encore.dev/sdk/config";

export const stripeKey = secret("StripeKey"); // declared in the same scope as the config

export interface Payments {
  providerUrl: string;
  apiKey: Secret<"StripeKey">;
}
export const payments = config<Payments>("payments");

const auth = `Bearer ${payments().apiKey()}`;
```

Config files can't set secret fields.

## Overlays and tests

Overlays merge over the base file: `checkout.production.config.toml` (an environment type: `local`, `test`, `development`, `preview`, `production`), `checkout.@prod-eu.config.toml` (one environment), `checkout.user.config.toml` (gitignored, your `encore run` only). `.json` works for every layer.

Tests read `checkout.test.config.toml` over the base. Override one test's value:

```ts
import { setConfig } from "@encore.dev/sdk/testing";
import { Duration } from "@encore.dev/sdk/config";

setConfig(checkout, { maxItems: 5, paymentTimeout: Duration.parse("10s") });
```

`setConfig` validates against the schema. Import `Duration` as a value (not `import type`) to call `Duration.parse`.

## App metadata

```ts
import { appMeta } from "@encore.dev/sdk";

const { environment, build, deploy } = appMeta();
environment.type;  // "production" | "development" | "ephemeral" | "test"
environment.cloud; // "aws" | "gcp" | "azure" | "encore" | "local"
environment.name;  // "local" under encore run
build.revision;
deploy.worker;     // worker name in a worker process, else undefined
```

`appMeta().gateways` and `.frontends` hold `{ name, url, origins }` for components this service looks up or hosts. Don't mutate the returned object.

## Gotchas

- `environment.type` is `"development"` under `encore run`, but the config overlay for local runs is `<name>.local.config.toml`. Branch on `environment.name === "local"` or `cloud === "local"` to detect local runs in code.
- Keep secret values out of config files; use `Secret<"Name">` fields.
- Prefer a config over `process.env` for typed settings: it is validated before the service starts and visible to `encore config show`.
