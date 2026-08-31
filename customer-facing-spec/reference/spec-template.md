# Customer-Facing Product Specification — Template

> Narrative, external-audience spec. Fill only the sections that apply; omit the rest.
> Every line must pass the allow-list test in `redaction-rules.md`.

## 1. Overview
- **Product / feature name:**
- **Audience:** (which customers / partners this is written for)
- **Purpose of this document:** (evaluation, integration, contractual reference)
- **One-paragraph summary:** What the product does and the value it delivers, in plain language. Behavior and outcomes only — no internals.

## 2. Capabilities
A prose or bulleted description of what the product can do, from the user's perspective. Each capability stated as an observable behavior or outcome the customer can rely on. No implementation detail.

## 3. User-Facing Behavior
How the product behaves in the situations the customer cares about: inputs it accepts, outputs it produces, states it moves through, and what the user sees/experiences. Describe the *contract*, not the mechanism.

## 4. Integration & Partner Requirements
What a partner must do to work with the product: supported interfaces, required inputs/formats, prerequisites, supported platforms/versions, and the responsibilities on each side. Describe required behavior and contracts — not how your side fulfills them internally.

## 5. Data Handling (external view)
What data the customer provides, what the product returns, retention/visibility commitments that are customer-relevant, and data-format contracts. State only what is appropriate to disclose externally; defer specifics to the redaction rules.

## 6. Limits, Performance & SLAs
Customer-relevant limits (rates, sizes, quotas), performance characteristics you are willing to commit to externally, availability/SLA statements, and supported scale. Only commitments cleared for external disclosure.

## 7. Security & Compliance Posture (external statements only)
Customer-relevant security and compliance facts: certifications held, standards adhered to, encryption-in-transit/at-rest commitments stated at the level you publish externally, and data-protection commitments. **No internal control implementation, no infrastructure, no vendor names** unless already public.

## 8. Versioning & Change Policy
How the product/spec is versioned, how changes and deprecations are communicated to customers/partners, and compatibility commitments.

## 9. Support & Contact
How customers/partners get help, escalation paths, and where to find further public documentation.

## 10. Glossary
Define external-facing terms used in this document so partners and customers interpret them consistently.

---
### Appendix: Leak-Check Report (filled at delivery)
- ✅ Categories confirmed clean:
- ⚠️ Borderline statements (verbatim → risk category → proposed rewrite):
- ❓ Open `[REDACTED …]` items needing a user decision:
