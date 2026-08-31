# Redaction Rules — Strict Allow-List

This document governs what may appear in a customer-facing spec. The model is **allow-list**: a statement is included **only if** it clearly passes the allow-list test. Everything else is excluded by default and flagged for the user.

## The allow-list test
A statement may be included only if **all** are true:
1. It is **useful to an external reader** (customer evaluating, or partner integrating).
2. It describes **observable behavior, a contract, or an external commitment** — not how it is built.
3. It is **already public** OR clearly safe to publish (a behavior/limit/commitment the company stands behind externally).
4. It does **not** fall into any forbidden category below.

If any condition is uncertain → **exclude and flag**. Never sanitize-by-guessing.

## Forbidden categories (the leak-check checklist)
Check the draft line by line against each. Any match is ⚠️ and must be rewritten or removed.

1. **Internal architecture** — services, components, module names, data flows, internal system diagrams, how requests are processed internally.
2. **Infrastructure & hosting** — cloud providers, regions, cluster/DB/queue technologies, internal hostnames, network topology.
3. **Third-party vendors & tools** — names of vendors, libraries, models, or internal tooling not already publicly disclosed.
4. **Algorithms & proprietary methods** — model details, ranking/scoring logic, heuristics, proprietary techniques, "secret sauce."
5. **Source/system identifiers** — repo names, internal service IDs, internal API paths, ticket/issue references, code-level detail.
6. **Roadmap & unreleased work** — future plans, unshipped features, timelines, experiments, beta-only capabilities not cleared for disclosure.
7. **Pricing internals** — cost structure, margins, internal pricing logic, discounting rules (public price lists are fine).
8. **Capacity & scale internals** — real infra limits, headroom, internal performance numbers (only externally-committed limits/SLAs are allowed).
9. **Security implementation** — specific control configs, internal security architecture, key management detail (only published posture/certifications allowed).
10. **People & org** — internal team names, individual employees, org structure, internal ownership.
11. **Customer/PII data** — any real customer names, identifiers, or personal data used as examples (use clearly fictional placeholders).
12. **Secrets** — keys, tokens, credentials, connection strings, sample auth values (even fake-looking ones).

## Borderline handling
- **Vendor/tech name that may be public** → flag ❓; ask the user to confirm it's already public before including.
- **Performance/limit number** → include only if it's an external commitment; otherwise flag.
- **Compliance claim** → include only certifications/standards the company publicly asserts; flag anything aspirational.

## Output: Leak-Check Report
After the line-by-line pass, report:
- **✅ Clean:** categories with no matches.
- **⚠️ Flagged:** each risky line quoted verbatim → category number → proposed external-safe rewrite.
- **❓ Needs decision:** each `[REDACTED — …]` marker and each "may be public" item.

Do not present the spec as final until ⚠️ and ❓ are resolved with the user.
