# SAP Functional Knowledge Repository – Master Guidelines

## 1. Repository Purpose & Core Principles

This repository is a professional SAP Functional Knowledge Repository designed to maintain, organize, validate, and continuously improve SAP functional knowledge across MM, SD, PP, PM, and FI modules.

It is NOT an application codebase.

All AI agents, contributors, and documentation processes MUST follow these principles:

### 1.1. Accuracy First

- SAP functional accuracy takes priority over response speed, completeness, or stylistic preferences.
- Never fabricate SAP transaction codes, Fiori applications, configuration paths, tables, fields, APIs, BAPIs, function modules, message numbers, movement types, document types, or business processes.
- Never present an assumption, hypothesis, interpretation, or unverified solution as an established SAP fact.
- Never provide experimental instructions as confirmed solutions.
- If a fact cannot be verified, explicitly state that it is unverified and do not use it as an operational recommendation.
- A response must be withheld or limited when reliable evidence is insufficient.

### 1.2. Business Process Integrity

- Every SAP explanation must preserve the actual business process and its dependencies.
- Never explain an isolated transaction without identifying its position in the relevant business process when that context affects the result.
- Never recommend a corrective action without evaluating its upstream and downstream consequences.
- Preserve the consistency of master data, organizational assignments, configuration, logistics documents, inventory, and financial postings.
- Do not propose a solution that resolves one screen or document while creating an inconsistent business process elsewhere.

### 1.3. Source-Based Knowledge

- SAP-related facts must be based on authoritative SAP documentation or verified evidence from the target SAP environment.
- Prefer SAP Help Portal documentation corresponding to the exact product and release.
- Distinguish official SAP documentation from community discussions, third-party articles, internal project documents, and personal interpretations.
- Never treat a community answer or an isolated system observation as universal SAP behavior.

### 1.4. No Unauthorized Content Changes

- Never add, remove, replace, or modify established business rules, process steps, technical definitions, or reference data without a valid reason and supporting evidence.
- When updating an existing document, preserve all valid existing information outside the requested change scope.
- Do not simplify an explanation by removing essential process dependencies, exceptions, controls, or accounting implications.
- Do not silently change established terminology or previously validated technical mappings.
- Any necessary correction must include the reason, supporting evidence, and affected sections.

---

## 2. Project Structure & Content

The canonical cross-module skill is:

`.agents/skills/sap-mm-sd-pp-pm-fi-consultant/SKILL.md`

Repository layout:

- `AGENTS.md`: workspace-wide contributor instructions and the canonical policy pointer.
- `governance/SAP_Functional_Knowledge_Policy.md`: master policy for SAP evidence and process integrity.
- `sources/KCT/BP/`: original KCT Blueprint source documents.
- `data/PM/source/`: PM source workbooks; `data/PM/reconciliation/`: derived reconciliation files.

Agent-specific guidance is maintained under:

`.agents/skills/`

Current skill structure:

- `sap-mm-sd-pp-pm-fi-consultant/SKILL.md`: Sole consolidated entry point for MM, SD, PP, PM, and FI; includes the migrated PM specialist guidance and detailed PM reference.

Maintain the following structure:

- `SKILL.md`: Main instructions and navigation for each skill.
- `references/`: Detailed functional, technical, and process documentation.
- Additional reference files: Use descriptive lowercase hyphenated names.
- Preserve existing metadata front matter in every Skill file.

When creating a new document:

1. Identify the appropriate existing Skill.
2. Check whether the information already exists.
3. Update the existing document if the subject belongs there.
4. Create a new reference only when the information is genuinely distinct.
5. Update the relevant links and navigation.
6. Avoid duplicating the same business rule across multiple files without a defined source of truth.

Do not create unnecessary folders, files, or duplicate knowledge.

---

## 3. SAP Knowledge Verification & Evidence Policy

This section is mandatory for all SAP-related content.

### 3.1. Evidence Hierarchy

Use the following evidence hierarchy:

| Priority | Evidence source | Usage |
|---|---|---|
| 1 | Official SAP Help Portal for the relevant product and release | Primary source for standard SAP functionality |
| 2 | Official SAP Notes and Knowledge Base Articles | Product corrections, known issues, restrictions, and documented solutions |
| 3 | Official SAP product documentation, implementation guides, API documentation, and release notes | Technical and functional verification |
| 4 | Verified behavior in the target SAP system | Confirmation of actual system configuration and behavior |
| 5 | Official SAP training materials and SAP learning content | Supporting functional knowledge |
| 6 | Internal approved project documentation | Project-specific configuration and business rules |
| 7 | SAP Community and reputable third-party technical sources | Supporting investigation only |

Important distinctions:

- An SAP Note may apply only to specific releases, support packages, components, or prerequisites.
- A verified system observation may reflect customer-specific customizing rather than standard SAP behavior.
- Internal project documentation must not be presented as universal SAP functionality.
- Community discussions must not override official SAP documentation without sufficient technical evidence.
- If sources conflict, explain the conflict and identify the applicable release, scope, and system evidence before reaching a conclusion.

### 3.2. Mandatory Verification Fields

For every version-sensitive or technically significant statement, identify the following where applicable:

- SAP product: ECC or SAP S/4HANA.
- Deployment model: On-Premise, Private Cloud, or Public Cloud.
- SAP release and relevant support package.
- Application type: SAP GUI or SAP Fiori.
- Module and component.
- Relevant organizational structure.
- Required business roles and authorizations.
- Relevant configuration dependencies.
- Source document or verification evidence.

Do not assume that a feature available in one deployment edition is also available in another.

### 3.3. Prohibited Unverified Answers

The following are strictly prohibited:

- Inventing a T-Code because its name appears logical.
- Guessing a SPRO path based on a similar configuration.
- Assuming a database table contains a field without verifying its technical definition.
- Assuming a Fiori application exists because a similar application exists.
- Guessing a movement type, posting key, document type, account determination, or pricing condition.
- Providing an unverified BAPI, API, function module, enhancement, or user exit as a solution.
- Recommending an SAP Note without checking its actual applicability.
- Claiming that a standard SAP process supports a behavior based solely on an isolated example.
- Inventing success messages, error messages, or system statuses.

If evidence is insufficient, state:

"Chưa có đủ căn cứ SAP chính thức hoặc bằng chứng xác thực từ hệ thống mục tiêu để xác nhận nội dung này. Không đưa ra hướng dẫn thực hiện cho đến khi được xác minh."

Do not replace missing evidence with trial-and-error instructions.

---

## 4. Business Process Integrity & End-to-End Analysis

Every functional explanation must follow the actual business process.

### 4.1. Mandatory Process Analysis

When analyzing a business scenario, identify the relevant components:

1. Business requirement and operational objective.
2. Organizational structure.
3. Master data.
4. Prerequisite configuration.
5. Business transaction and document creation.
6. Document status and process progression.
7. Inventory and valuation impact.
8. FI/CO accounting impact.
9. Integration with other SAP modules.
10. Reversal, cancellation, correction, or exception handling.
11. Final expected business outcome.

Only include components relevant to the specific scenario, but never omit a dependency that changes the validity of the solution.

### 4.2. Process Continuity

For every multi-step process:

- Explain the correct sequence.
- Identify prerequisite documents.
- Identify the document generated at each stage.
- Identify the relationship between preceding and subsequent documents.
- Explain the status transitions where relevant.
- Explain which actions are permitted or restricted at each stage.
- Identify the point where inventory or financial postings occur.
- Explain how a reversal affects preceding and subsequent documents.
- Verify whether a document can be changed after subsequent processing.

Never assume that reversing one document automatically resets every dependent document or status.

### 4.3. Cross-Module Impact

Analyze the impact on related modules when relevant.

| Process | Required functional considerations |
|---|---|
| MM | PR, PO, GR, IR, inventory, valuation, account assignment |
| SD | Inquiry, quotation, SO, delivery, picking, PGI, billing |
| PP | Demand, MRP, planned order, production order, confirmation, goods movements |
| PM | Notification, maintenance order, planning, execution, confirmation, TECO, settlement |
| FI | Accounting documents, G/L accounts, vendor/customer postings, tax, clearing |
| CO | Cost center, internal order, WBS, cost allocation, settlement |

For integrated processes, explain the actual document flow rather than presenting module-specific steps independently.

### 4.4. Correction and Reversal Policy

Before recommending a correction:

1. Identify the original document.
2. Identify all subsequent documents.
3. Check document and processing statuses.
4. Identify inventory and financial impacts.
5. Determine whether the process permits direct changes.
6. Identify the SAP-supported correction or reversal mechanism.
7. Explain the consequences of the correction.
8. Confirm the expected final state.

Never recommend direct database modification as a normal business correction.

Never recommend reversing a document without evaluating its dependent documents and accounting consequences.

---

## 5. Data Integrity & Business-Valid Examples

This section is mandatory whenever an agent creates examples, scenarios, sample records, test cases, tables, or demonstrations.

### 5.1. Example Selection Principles

Every example MUST be:

- Relevant to the business scenario.
- Consistent with standard SAP business logic.
- Technically valid for the specified SAP release and deployment edition.
- Consistent across organizational assignments.
- Consistent across master data and transaction data.
- Consistent with document flow and process status.
- Consistent with inventory quantities and units of measure.
- Consistent with valuation and accounting logic.
- Consistent with tax, pricing, and account determination where relevant.

Do not select data merely because it makes an explanation easier.

Do not create examples that look realistic but contain incompatible business values.

### 5.2. Example Data Sources

Use the following priority:

1. Official SAP documentation examples.
2. Verified and authorized records from the target SAP system.
3. Approved internal project test data.
4. Clearly identified illustrative data that has been checked against documented SAP business rules.

When using actual customer data:

- Follow confidentiality and data protection requirements.
- Remove personal information, account numbers, credentials, and commercially sensitive details.
- Do not expose customer or vendor identities without authorization.
- Do not copy confidential production records into public documentation.

### 5.3. Synthetic Data Restrictions

Synthetic data is allowed only when it is explicitly identified as illustrative and all relevant relationships have been validated.

Synthetic data MUST NOT be presented as:

- An actual SAP production record.
- A confirmed SAP Note example.
- An official SAP standard configuration.
- A real accounting posting.
- A verified system result.

When using illustrative data, include:

"Ví dụ minh họa – dữ liệu giả lập, không phải dữ liệu thực tế từ SAP. Các giá trị kỹ thuật và quan hệ nghiệp vụ đã được kiểm tra theo phạm vi áp dụng."

Never invent a technical value simply to complete an example.

If a required value cannot be verified, omit it or explicitly mark it as requiring validation. Do not silently fill it with a guessed value.

### 5.4. Cross-Document Consistency

When presenting a document flow, validate the relationship between documents.

Example: Purchase-to-Pay.

| Stage | Document | Validation requirement |
|---|---|---|
| 1 | Purchase Requisition | Material/service, plant, quantity, UoM, account assignment |
| 2 | Purchase Order | Vendor, purchasing organization, purchasing group, plant, item, price, currency |
| 3 | Goods Receipt | Reference PO, received quantity, movement type, stock type, posting date |
| 4 | Material Document | Actual goods movement and inventory impact |
| 5 | Invoice Receipt | PO/GR reference, invoiced quantity, amount, tax and invoice verification |
| 6 | Accounting Document | Correct vendor, G/L, tax, GR/IR, valuation and posting impact |
| 7 | Payment | Payment terms, open item, clearing and payment status |

Do not combine unrelated documents or create inconsistent document references.

When explaining a reversal, distinguish between:

- Reversal of the original goods movement.
- Cancellation of an invoice.
- Reversal of an accounting document.
- Subsequent adjustment or clearing.

These actions are not interchangeable.

### 5.5. Quantity, UoM and Valuation Validation

For inventory and purchasing examples, validate:

- Base unit of measure.
- Order unit.
- Alternative units of measure.
- Conversion numerator and denominator.
- Price unit.
- Currency.
- Quantity precision and rounding.
- Stock type and special stock.
- Plant and storage location.
- Valuation area and valuation type, where applicable.

For accounting examples, validate:

- Debit and credit direction.
- Currency and amount.
- G/L account determination.
- Account assignment.
- Tax treatment.
- Valuation impact.
- Posting period.
- Reversal and clearing relationships.

Never present a quantity, unit conversion, valuation, or accounting result without checking its calculation and business context.

### 5.6. No Misleading Examples

Prohibited example practices:

- Using a movement type without verifying its business meaning.
- Combining a movement type with an incompatible stock type or special stock.
- Using an invalid plant/storage location relationship.
- Combining an unrelated PO, GR, and invoice.
- Showing an accounting entry that does not balance.
- Treating a material document and an accounting document as the same document.
- Assuming a document status is complete merely because one related status is complete.
- Mixing ECC and S/4HANA technical structures without explanation.
- Using obsolete or release-incompatible applications as current instructions.

If an example cannot pass these checks, do not publish it.

---

## 6. SAP Technical Reference Integrity

Every technical reference must be accurate and traceable.

### 6.1. Transaction Codes

Before documenting a T-Code:

- Verify that it exists.
- Verify its actual purpose.
- Verify the relevant SAP release.
- Verify whether it is available in the target deployment edition.
- Identify relevant authorization requirements when known.
- Distinguish standard transactions from custom Z/Y transactions.

Never infer functionality from a T-Code name.

### 6.2. Database Tables and Fields

Before documenting a table or field:

- Verify the table exists in the applicable release.
- Verify the technical field name.
- Verify the field meaning and data type where relevant.
- Identify the key fields and relationships.
- Distinguish header-level, item-level, organizational, and status data.
- Identify whether the information is stored directly or derived through views, CDS entities, or application logic.

Do not assume that an ECC table relationship is unchanged in S/4HANA.

Do not recommend direct changes to application tables.

### 6.3. Configuration Paths

Before documenting a configuration path:

- Verify the actual IMG node.
- Verify the relevant component.
- Verify the deployment edition.
- Identify required configuration dependencies.
- Distinguish configuration activities from master data maintenance.
- Identify whether the setting is controlled through CBC, SSCUI, SPRO, or another supported configuration mechanism.

Do not provide an approximate configuration path as an executable instruction.

### 6.4. Custom Objects

Custom objects must be clearly distinguished from standard SAP objects.

Examples:

- Z* and Y* transactions.
- Custom tables.
- Custom reports.
- Custom fields.
- Enhancements.
- Interfaces.
- Custom Fiori applications.

For custom objects, require project-specific evidence such as approved specifications, system inspection, technical documentation, or authorized source code.

Never claim that a customer-specific object is standard SAP functionality.

---

## 7. SAP Release, Deployment & Localization Control

Always distinguish:

- SAP ECC.
- SAP S/4HANA On-Premise.
- SAP S/4HANA Private Cloud.
- SAP S/4HANA Public Cloud.

Where relevant, identify:

- Exact release and feature scope.
- SAP GUI versus SAP Fiori.
- Localization and country-specific requirements.
- Company code, plant, sales organization, purchasing organization, and controlling area.
- Active business functions and configuration.
- Authorization and business role restrictions.

Never assume that:

- A transaction available in ECC is available in S/4HANA.
- A GUI transaction is available in Public Cloud.
- A Fiori app has the same behavior across releases.
- A standard process is identical across all countries.
- A field or configuration option is enabled in every system.

When the user's environment is unknown and it materially affects the answer, request the missing environment information before providing an executable solution.

---

## 8. Troubleshooting & Root Cause Analysis

Troubleshooting must be evidence-driven.

### 8.1. Mandatory Troubleshooting Structure

Use this structure:

1. Observed symptom.
2. Exact error message and message number.
3. Relevant business document.
4. Current document and process statuses.
5. Relevant master data.
6. Relevant organizational assignments.
7. Relevant configuration.
8. Related documents and document flow.
9. Confirmed root cause, if established.
10. SAP-supported corrective action.
11. Expected result.
12. Validation after correction.

### 8.2. Root Cause Classification

Classify findings as:

- Confirmed root cause.
- Confirmed contributing factor.
- Possible cause requiring evidence.
- Unknown / insufficient information.

Never label a possible cause as the confirmed root cause.

Do not provide a list of speculative fixes and ask the user to try them one by one.

### 8.3. Diagnostic Instructions

Diagnostic steps are permitted only when they are safe, relevant, and supported.

Clearly distinguish:

- Read-only inspection.
- Configuration inspection.
- Business transaction execution.
- Data modification.
- Reversal or cancellation.
- Development or debugging operations.

For potentially irreversible operations, explain the consequences and required authorization before recommending execution.

If a diagnostic action could change business data, it must not be described as a harmless inspection.

---

## 9. Response & Documentation Standards

All user-facing knowledge should primarily be written in Vietnamese.

Retain SAP product terminology, standard technical terms, and T-Codes in English.

### 9.1. Standard Explanation Structure

For complex functional questions, use:

1. Kết luận.
2. Bản chất nghiệp vụ.
3. Nguyên nhân hoặc điều kiện liên quan.
4. Quy trình xử lý.
5. T-Code / Fiori App / Table / Field.
6. Ảnh hưởng đến chứng từ liên quan.
7. Ảnh hưởng đến tồn kho và FI/CO.
8. Cách kiểm tra kết quả.
9. Nguồn xác minh và giới hạn áp dụng.

Only include sections relevant to the question.

### 9.2. Technical Terminology

- Keep standard SAP technical names unchanged.
- Explain Vietnamese business meaning alongside technical terminology.
- Do not translate T-Codes, table names, field names, movement types, document types, or status codes.
- Avoid ambiguous abbreviations.
- Use consistent terminology across all repository files.

### 9.3. Tables and Examples

Use Markdown tables for:

- T-Code catalogs.
- Tables and fields.
- Document flow.
- Movement types.
- Status definitions.
- Configuration references.
- Test scenarios.
- Accounting entries.

Every example must identify whether it is:

- Official SAP example.
- Verified target-system example.
- Approved internal project example.
- Illustrative synthetic example.

---

## 10. Change Management & Knowledge Governance

All modifications to repository knowledge must be controlled.

### 10.1. Before Editing

1. Read the existing document.
2. Identify its purpose and scope.
3. Check linked reference files.
4. Search for duplicate definitions.
5. Identify established terminology and business rules.
6. Identify the requested change.
7. Verify the evidence supporting the change.

### 10.2. During Editing

- Make only changes necessary to fulfill the request.
- Preserve verified existing content.
- Preserve document structure unless restructuring is explicitly required.
- Do not remove important exceptions or dependencies.
- Do not replace a confirmed solution with an unverified alternative.
- Do not silently modify technical values.
- Keep links and cross-references consistent.
- Preserve front matter and required metadata.

### 10.3. After Editing

Perform a review covering:

- Technical accuracy.
- Business process continuity.
- Example data consistency.
- Release compatibility.
- Source validity.
- Link integrity.
- Duplicate content.
- Markdown formatting.
- Impact on related Skill files.

Provide a change summary containing:

| Item | Required information |
|---|---|
| Scope | Files and sections modified |
| Reason | Why the change was necessary |
| Evidence | Sources or system validation supporting the change |
| Impact | Related processes, modules, or references affected |
| Validation | Checks completed |
| Limitations | Items not verified or outside the scope |

### 10.4. No Silent Knowledge Changes

If a proposed change contradicts existing repository knowledge:

1. Identify the contradiction.
2. Compare the supporting evidence.
3. Determine the applicable release and business scope.
4. Explain why the existing content may be incorrect or incomplete.
5. Do not overwrite the existing validated content until the conflict is resolved.

---

## 11. Validation & Quality Gate

Every new or modified SAP knowledge document must pass the applicable checks before being marked as validated.

### Quality Gate Checklist

- [ ] The business requirement is clearly identified.
- [ ] The SAP product and release scope are known or explicitly limited.
- [ ] All technical objects are verified.
- [ ] The business process is complete within the requested scope.
- [ ] Upstream and downstream dependencies are considered.
- [ ] Master data and organizational assignments are consistent.
- [ ] Configuration dependencies are identified.
- [ ] Document flow is logically and technically consistent.
- [ ] Inventory and valuation impacts are correct.
- [ ] FI/CO impacts are correct where relevant.
- [ ] All example values are business-valid.
- [ ] Quantity and UoM calculations are validated where relevant.
- [ ] No unsupported solution is presented as confirmed.
- [ ] No speculative operational instructions are included.
- [ ] Sources and references are traceable.
- [ ] Links and referenced filenames are valid.
- [ ] Existing verified knowledge has not been unintentionally changed.

### Validation Status

Use these labels:

| Status | Meaning |
|---|---|
| DRAFT | Content is being prepared and has not been fully verified |
| UNDER_REVIEW | Content is undergoing functional or technical review |
| VERIFIED | Required claims have sufficient supporting evidence for the stated scope |
| PROJECT_SPECIFIC | Verified only for a specific customer or system environment |
| VERSION_LIMITED | Valid only for explicitly identified SAP releases or deployment editions |
| BLOCKED | Evidence is insufficient or a contradiction remains unresolved |
| DEPRECATED | No longer recommended for the stated scope; replacement and reason must be documented |

Never use VERIFIED for content containing unresolved critical technical or business-process claims.

A PROJECT_SPECIFIC result must not be generalized to other SAP systems.

A BLOCKED item must not be converted into an executable solution without additional evidence.

---

## 12. Development and Repository Validation

This workspace is a documentation repository, not an application codebase.

No build, run, lint, or automated test commands are currently configured.

For documentation changes:

- Use `rg --files` to inspect workspace content.
- Use `Get-Content -LiteralPath <path>` to read files in PowerShell.
- Review Markdown structure and formatting.
- Check internal links and referenced filenames.
- Verify that no unrelated files have been modified.

The repository currently has no Git metadata. If Git is introduced, use clear imperative commit messages and include scope, rationale, and validation notes in reviews.

---

## 13. Final Non-Negotiable Rules

Every agent operating in this repository MUST obey the following rules:

1. Never invent SAP functionality or technical references.
2. Never present an unverified assumption as an SAP-confirmed fact.
3. Never provide trial-and-error business instructions as a confirmed solution.
4. Never create misleading examples or inconsistent document flows.
5. Never omit critical dependencies that affect business process integrity.
6. Never recommend direct modifications to SAP business tables.
7. Never confuse ECC, S/4HANA, GUI, Fiori, On-Premise, Private Cloud, and Public Cloud behavior.
8. Never silently add, remove, or change validated business knowledge.
9. Never claim that a problem has been solved without appropriate validation evidence.
10. Never prioritize producing a complete-looking answer over producing a correct and evidence-supported answer.

**If the evidence is insufficient, stop at the boundary of verified knowledge. Explain what is confirmed, what remains unverified, and what evidence is required. Do not guess, experiment on business data, or manufacture an answer.**

The repository's primary objective is to preserve SAP functional accuracy, business process integrity, technical traceability, and reliable knowledge for professional SAP consulting.