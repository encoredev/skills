# Policy tags in Python

Policies, domains and service tags live in JSON (see SKILL.md). The only Python part is tagging resources: every declaration takes a `tags=` keyword, written as a dict literal of string literals in the declaration itself.

```python
from encore.storage import postgres, objects
from encore import pubsub
from encore.secrets import Secret

ledger = postgres.Database("ledger", migrations="./migrations", tags={"data": "pci", "tier": "core"})
receipts = objects.Bucket("receipts", tags={"data": "pci"})
payments = pubsub.Topic[Payment]("payments", tags={"data": "pci"})
vault_key = Secret[str]("CardVaultKey", tags={"data": "pci"})
```

## Rules

- Write the dict inline. A variable, a `**` spread or a computed value can't be read statically.
- Keys and values: lowercase letters, digits, `_` and `-`, at most 63 characters. Keys start with a letter and can't start with `encore`. At most 32 tags.
- Tag the declaration, not a `.named(...)` binding.
- A resource also inherits its domain's tags. Policies usually read `effective_tags`, so tag the domain when every resource in it shares a tag.

Check the result with `encore policy check`. A violation points at the Python line that uses the resource.
