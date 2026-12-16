# Extensions (`extensions` and `extensions/<name>/`)

**Extensions** let vendors, partners, and tool authors add their own configuration to a factory without changing the core schemas.

- **Path:** `factory.yaml` (`extensions` key) and `extensions/<name>/`
- **Schema:** [`schemas/factory.schema.json`](../schemas/factory.schema.json) (`$defs.extensions`)
- **Specification:** [`SPEC.md` §5.9](../SPEC.md#59-extensions-factoryyaml--extensions-and-extensionsname)

---

## Example

A fictional partner, Acme, provides an audit extension. The factory declares it, sets its options in `x-acme`, and keeps its policy file in `extensions/acme/`:

```text
my-factory/
├── factory.yaml
└── extensions/
    └── acme/
        └── audit-policy.yaml
```

```yaml
# factory.yaml
schemaVersion: "0.2.0"
name: storefront-factory

repositories:
  - owner: example-org
    name: storefront

extensions:
  acme:
    version: "1.0"
    required: true
    documentation: https://acme.example/factory-extension

x-acme:
  auditPolicy: extensions/acme/audit-policy.yaml

workerDefaults:
  model: claude-sonnet-4-6
```

The keys inside `x-acme` and the contents of `extensions/acme/` are defined by Acme, not by this specification.

---

## Overview

- **Settings stay next to what they configure:** `x-<name>` also works on workers, runners, stages, and other objects that accept `x-` fields, so an extension can configure one worker without a separate file.
- **The folder is optional:** Use `extensions/<name>/` for policies, templates, or other files. Small extensions need only `x-<name>`.
- **Required or optional:** Extensions are optional by default, so a runtime that does not support one ignores it. Set `required: true` if the factory must not run without it.
- **Existing `x-` fields still work:** Declaring an extension is needed only to mark it required, record its version, or add a folder.

## Publishing an extension

1. Choose a distinctive name, such as your company or product name. There is no central registry.
2. Document the `x-<name>` fields you support, where they can appear, and any files you expect in `extensions/<name>/`.
3. Tell users whether to set `required: true`.
4. Consider publishing a JSON Schema for your fields so editors and CI can validate them.
