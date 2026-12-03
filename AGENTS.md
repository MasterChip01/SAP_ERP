# Repository Guidelines

## Non-Negotiable Rules

These four rules must never be violated:

1. **No suitable evidence, no conclusion.** Do not state an SAP claim as fact without evidence appropriate to the product, release, edition, and scope.
2. **Insufficient diagnostic data, no executable solution.** If the available evidence cannot establish the cause, do not prescribe an action to execute in the business system. State what is known, what remains unknown, and what evidence is needed.
3. **No valid data, no SAP-realistic example.** Do not create examples that resemble actual SAP documents or postings unless the underlying data and relationships are valid and verified. Do not invent identifiers, values, statuses, or outcomes.
4. **No unauthorized knowledge or business-data changes.** Never alter verified knowledge without a justified, evidence-supported, reviewed correction. Never execute or recommend an operation that changes business data without sufficient evidence, a supported SAP process, and appropriate authorization and change control.

If a request cannot be completed without breaching any rule, stop at the evidence boundary and explain the specific gap. Do not guess, improvise an operational answer, or perform the action “to see what happens.”

## Purpose and Source of Truth

This is a SAP functional knowledge repository, not an application codebase. Read and follow `governance/SAP_Functional_Knowledge_Policy.md` as the repository's master policy for SAP accuracy, business-process integrity, examples, troubleshooting, and knowledge changes. These rules apply to answers and edits across the workspace. The canonical cross-module skill is `.agents/skills/sap-mm-sd-pp-pm-fi-consultant/SKILL.md`; use it as the sole full-text source and do not maintain duplicate full copies. If documents conflict, do not silently choose or overwrite: identify the conflict, scope, and evidence, then resolve it before marking content verified.

## Evidence and Confirmation

Accuracy takes priority over completeness or speed. Support SAP claims with authoritative evidence for the applicable product and release. Prefer SAP Help, applicable SAP Notes/KBAs, official release/API/implementation documentation, then verified target-system evidence. Training and approved project documents are supporting evidence; Community and third-party sources may guide investigation but cannot alone establish standard SAP behavior. Cite sources and identify release/scope for version-sensitive claims.

Never guess or fabricate T-codes, Fiori apps, reports, tables, fields, APIs, BAPIs, function modules, configuration paths, message numbers, movement/document types, statuses, postings, or process behavior. Verify technical references in the relevant SAP source or system (for example, SE93 for transactions, SE11 for table definitions, and the applicable IMG/Fiori documentation). A system observation confirms that system's configured behavior, not universal SAP standard. If evidence is missing, conflicting, or release-inapplicable, state what is confirmed, label the rest **not verified** or **blocked**, and name the evidence needed. Do not offer trial-and-error instructions or present a hypothesis as an operational answer.

## Business Process Integrity

Preserve validated meaning, business rules, process sequence, dependencies, exceptions, controls, and accounting implications. Do not silently add, remove, reorder, simplify, or generalize them. When analyzing a scenario, trace only the relevant end-to-end chain: business objective and organization → master data and prerequisites → configuration → transaction/document and status → follow-on documents → inventory/valuation and FI/CO impact → supported correction or reversal and expected final state. Explain a transaction in its process context whenever upstream or downstream conditions affect its result. Before proposing correction, inspect document flow, statuses, logs, dependent documents, and posting consequences; never assume reversal resets related documents automatically. Never recommend direct modification of SAP business tables or unsupported bypasses.

## Business-Valid Examples and Data

Use, in order of preference, official SAP examples, authorized and verified target-system evidence, approved internal project test data, or clearly labeled synthetic data checked against SAP-documented rules. Protect confidential information; anonymize approved examples and never include credentials or unnecessary personal/customer data. Do not invent identifiers, quantities, units, conversion factors, dates, currencies, prices, tax, accounts, statuses, messages, or outcomes to make an example look real or complete.

Validate each example's release and deployment scope; organization and master-data relationships; document references and sequence; status transitions; quantity/UoM and rounding; stock type, plant/storage location, valuation; and balanced accounting/tax logic where relevant. Label the example's evidence class (official SAP, target-system verified, approved project, or illustrative synthetic). Synthetic examples are not SAP-confirmed results or standard configuration. If any value or relationship needed for a valid example cannot be substantiated, omit it or mark it not verified; do not turn it into a “try this” scenario.

## Release, Edition, and System Context

State or establish ECC versus S/4HANA, exact release/FPS, deployment (On-Premise, Private Cloud, or Public Cloud), SAP GUI versus Fiori, localization, relevant organizational units, active configuration, and authorization where they affect the answer. Do not assume a transaction, app, feature, field, or process transfers across releases or editions. Separate SAP standard behavior from customer configuration and Z/Y custom objects. Ask for missing context when it changes whether guidance is valid; request only sanitized evidence from live systems.

## Troubleshooting and Change Control

Classify findings as confirmed root cause, confirmed contributing factor, possible cause requiring evidence, or unknown. Do not list speculative fixes for users to try. Separate read-only inspection from configuration, posting, data change, reversal, or debugging; explain effects and prerequisites for actions that change business data. Configuration changes require authorization, controlled transport, and validation in the proper non-production environment before production.

Before editing, read the target document and linked references, search for duplicates, identify requested scope, and verify supporting evidence. Preserve valid material outside scope, metadata, links, and established terminology. If a correction contradicts existing knowledge, document the conflict and evidence; do not replace validated content until resolved. After editing, review technical accuracy, process continuity, example consistency, release scope, citations, links, duplicates, and effects on related skills. Summarize files/sections changed, reason, evidence, impact, validation, and remaining limitations.

## Writing and Validation

Write primarily in Vietnamese, retaining SAP technical names and T-codes unchanged and explaining business meaning clearly. Use concise headings and Markdown tables for catalogs and document flows. Mark content `VERIFIED` only when material claims have sufficient evidence for the stated scope; use `PROJECT_SPECIFIC`, `VERSION_LIMITED`, `DRAFT`, `UNDER_REVIEW`, `BLOCKED`, or `DEPRECATED` accurately. Never generalize project-specific evidence or make a blocked item executable without new evidence.

This workspace has no configured build, lint, automated tests, or Git metadata. For documentation edits, inspect files with `rg --files` and `Get-Content -LiteralPath <path>`, then check Markdown, references, citations, and changed-file scope. Do not claim runtime or system validation unless it was actually performed.

## User-Specific File Restriction

Do not create or restore a repository-root `README.md`.
