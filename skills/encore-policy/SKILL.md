---
name: encore-policy
description: Encore Cloud SDK policies - rules written in CEL over the app model (services, resources, endpoints, calls, domains, tags) that Encore checks against the code on every parse and in CI with `encore policy check`. Use to enforce who may write a database, which domain may call which, what may be exposed, or to add domains and tags.
---

# Policies

A policy is a rule about the app that Encore checks every time it reads the code: "only services in `billing/payments` may write card data", "nothing is exposed except on the `api` gateway". A broken policy never stops `encore run`: the findings show next to the app's output, in `encore policy check`, and through the MCP `policy_check` tool.

## Domains and tags

- **Domain:** a directory with `encore.domain.json` (`name`, optional `description`, `tags`, `policies`). Everything declared below it belongs to it. Domains nest, and their ids are the names joined by `/`: `billing/payments`. The app is the root domain, with id `""`. A domain can't sit inside a service's directory. Domains don't change how the app builds or runs.
- **Tags:** string key/value pairs on domains (`encore.domain.json`), services and frontends (their manifest's `tags`), resources (the `tags` option of every resource declaration, written as literals), and endpoints of an API framework service (`encore-api`: `tags` in TypeScript's `api()` options, `Tags: api.Tags{...}` on Go's `api.Service`, `api.Group` and route). Keys and values use lowercase letters, digits, `_` and `-`, at most 63 characters; keys start with a letter and values may be empty. At most 32 tags per declaration, and keys starting with `encore` are reserved. Tag the declaration, not a `named` reference.
- For the tag syntax on resource declarations in the app's language, read `references/<lang>.md` (`typescript`, `go`, `python`, `rust`).
- `tags` is what something declares itself. `effective_tags` merges its domains' tags, outermost first, then its own (an endpoint's: domains, the service's manifest tags, then its own; a Go endpoint's own already merge its `api.Service` and `api.Group` tags). Policies usually read `effective_tags`. A missing tag reads as `""`, and `has(self.tags.x)` tests whether it is set.

## Writing a policy

Policies live in the `policies` list of `encore.app.json` (judging everything) or of an `encore.domain.json` (judging what is in that domain and the links with an end in it):

```json
{
  "name": "pci-writes",
  "subjects": ["resource_link"],
  "match": "self.resource.effective_tags.data == 'pci' && self.access >= Access.WRITE",
  "require": "within('billing/payments', self.service.domain)",
  "message": "{self.service.name} writes PCI data in {self.resource.name}"
}
```

| Field | Meaning |
| --- | --- |
| `name` | Unique in the file: lowercase letters, digits and `-`. |
| `subjects` | What it judges: `domain`, `service`, `frontend`, `gateway`, `resource`, `endpoint`, `resource_link` (a service's use of a resource), `service_link` (a call), `subscription_link`, `exposure_link` (an endpoint on a gateway). |
| `match` | Optional CEL choosing which subjects it applies to. |
| `require` | CEL each matched subject must make true. |
| `effect` | `deny` (the default: an error, and `encore policy check` fails) or `warn`. Introduce a rule as `warn` first. |
| `message` | Text with `{expression}` placeholders. Write `{{` and `}}` for literal braces. |

Expressions read `self` (the subject), `app` (the whole model) and `domain` (the policy's own domain). Encore adds three functions to CEL: `within(id, d)`, `glob(pattern, s)` and `reaches(service)` (the resources a service reaches directly, through calls, and through the subscribers of the topics it publishes to). Links carry `crossing` with `common`, `exits` and `enters` for the domain boundaries they cross. Enums are written by type: `Access.WRITE`, `Resource.Kind.BUCKET`, `Service.Language.GO`, `Endpoint.Protocol.HTTP`.

Run `encore policy eval` to see any field's value before relying on it. A policy that refers to a missing field, misspells a function or doesn't return a boolean is reported as `ENC0060` and left out until it's fixed. A violation is `ENC0061`, and points at the line of code that breaks it.

## Common rules

Each line is one entry of a `policies` list:

```text
{ "name": "one-gateway", "subjects": ["exposure_link"], "require": "self.gateway.name == 'api'" }
{ "name": "private-buckets", "subjects": ["resource"],
  "match": "self.kind == Resource.Kind.BUCKET && !within('marketing', self.domain)",
  "require": "!self.bucket.public" }
{ "name": "owned", "subjects": ["service"], "require": "has(self.effective_tags.team)", "effect": "warn" }
{ "name": "no-admin", "subjects": ["resource_link"], "require": "self.access < Access.ADMIN" }
{ "name": "no-calls-out", "subjects": ["service_link"],
  "match": "within(domain.id, self.caller.domain)", "require": "within(domain.id, self.callee.domain)" }
```

The last one belongs in an `encore.domain.json`, where `domain` is that domain.

## Check

```bash
encore policy list           # active policies, where each is declared, how many things break it
encore policy check          # every finding; non-zero exit on a deny violation or an unreadable policy
encore policy eval 'self.effective_tags' --subject service:billing
encore policy eval 'self.access' --subject 'resource_link:reports->postgres_database:ledger'
```

`check`, `list` and `eval` take `--json` for machine-readable output. Add `encore policy check` to CI next to `encore test`. Done when it exits 0, and each new rule has been seen to fire on a deliberate violation.
