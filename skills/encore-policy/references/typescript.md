# Policy tags in TypeScript

Policies, domains and service tags live in JSON (see SKILL.md). The only TypeScript part is tagging resources: every declaration takes a `tags` option, written as an object literal of string literals in the declaration itself.

```ts
import { Database } from "@encore.dev/sdk/storage/postgres";
import { Database as RedisDatabase } from "@encore.dev/sdk/storage/redis";
import { Bucket } from "@encore.dev/sdk/storage/objects";
import { Topic, Subscription } from "@encore.dev/sdk/pubsub";
import { CronJob } from "@encore.dev/sdk/cron";
import { secret, config } from "@encore.dev/sdk/config";
import { Counter } from "@encore.dev/sdk/metrics";
import { Field } from "@encore.dev/sdk/reqctx";

export const ledger = new Database("ledger", {
  migrations: "./migrations",
  tags: { data: "pci", tier: "core" },
});
export const sessions = new RedisDatabase("sessions", { tags: { data: "pii" } });
export const receipts = new Bucket("receipts", { tags: { data: "pci" } });
export const payments = new Topic<Payment>("payments", { tags: { data: "pci" } });
export const audit = new Subscription(payments, "audit", {
  handler: async (msg) => { await record(msg.data); },
  tags: { team: "risk" },
});
const settle = new CronJob("settle", { path: "/internal/settle", every: "1h", tags: { team: "payments" } });
const vaultKey = secret("CardVaultKey", { tags: { data: "pci" } });
export const vault = config<VaultSettings>("vault", { tags: { data: "pci" } });
export const charges = new Counter("charges", { tags: { data: "pci" } });
export const tenant = new Field<Tenant>("tenant", { tags: { data: "pii" } });
```

The ClickHouse `Database` and every metric class take `tags` the same way.

## Rules

- Write the object inline. A variable (`tags: PCI_TAGS`), a spread, or a computed value can't be read statically (ENC0059).
- Keys and values: lowercase letters, digits, `_` and `-`, at most 63 characters. Keys start with a letter and can't start with `encore`. Values may be empty. At most 32 tags.
- Tags on a `.named()` binding aren't accepted: tag the declaration.
- A resource also inherits its domain's tags; policies usually read `effective_tags`, so tag the domain when every resource in it shares a tag.

Check the result with `encore policy check`; a violation points at the TypeScript line that uses the resource.
