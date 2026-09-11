# FCL Compliance Guide

This document provides practical guidance for organizations, developers, and legal teams using software licensed under the **Fair Community License (FCL)** family. It is intended to help users understand their obligations and avoid common compliance mistakes.

> **Disclaimer:** This guide is for informational purposes only and does not constitute legal advice.

---

## 1. Identify the License Variant

The first step in compliance is determining which FCL variant applies to the software you are using:

- **FCL-Strict:** High protection; no commercial use.
- **FCL-Standard:** Balanced; internal use allowed, SaaS restricted.
- **FCL-Light:** Permissive embedding; standalone resale and SaaS restricted.
- **FCL-Open:** Fully permissive; aligns with open-source principles.
- **FCL-Evolution:** Time-based; transitions from Standard to Open.

**Always review the exact license file included in the repository and confirm the version (e.g., v1.0 or v1.1) — the two are not identical and compliance analysis should cite the correct one.**

---

## 2. Basic Compliance Requirements (All Variants)

Regardless of the variant, you must adhere to these core conditions:

### 2.1 Preserve Notices

- Retain all original copyright notices.
- Include the full license text in redistributed copies.
- Do not remove or alter attribution or trademark notices.

### 2.2 Respect Patent Retaliation

If you initiate patent litigation alleging that the Software infringes your patents, your rights under the license terminate automatically and immediately.

### 2.3 Follow Version-Specific Terms

License versions are immutable. Ensure you are referencing the correct version text applicable to the specific release you are using.

---

## 3. Variant-Specific Compliance

### 3.1 FCL-Strict

**Prohibited without a Commercial License:**

- Use in commercial or revenue-generating environments.
- Internal use within any business or organization.
- Embedding into commercial products or offering as a hosted service.

### 3.2 FCL-Standard

**Permitted:** Internal business operations; embedding if NOT the Primary Asset.  
**Prohibited without a Commercial License:**

- Offering the software as a **Hosted Service** (SaaS).
- Standalone commercial resale or building a product where the software is the **Primary Asset**.

### 3.3 FCL-Light

**Permitted:** Commercial use, internal operations, and embedding in larger systems.  
**Prohibited without a Commercial License:**

- Offering the software as a **Hosted/Managed Service**.
- Distribution as a **Standalone Commercial Product**.

### 3.4 FCL-Open

**Permitted:** Broad use, modification, SaaS deployment, and commercialization.  
**Obligations:** Maintain attribution, provide notice of modifications, and respect the patent retaliation clause.

### 3.5 FCL-Evolution

- **Protection Period:** Governed by **FCL-Standard** terms for four (4) years from the Initial Public Release Date.
- **After Change Date:** Automatically and irrevocably converts to **FCL-Open**.
- **Verification:** Users must verify the release date for each specific version to determine its current status.

---

## 4. Key Determinations

### 4.1 Hosted Service Assessment

You are likely operating a **Hosted Service** (requiring a Commercial License under Standard/Light) if you:

- Make the software's functionality available to third parties over a network.
- Expose its core functionality via an API.
- Operate it as a managed service or SaaS.

### 4.2 Primary Asset Assessment (FCL-Standard)

You are likely triggering **Primary Asset** restrictions if the software:

- Provides the core functional logic or value proposition of your product.
- Is marketed as the main engine or principal feature.
- Cannot be removed without fundamentally impairing the product's primary functionality.

As of FCL-Standard v1.1, the license text itself includes non-exhaustive illustrative examples to aid this determination: rebranding the Software's core engine as your product's main value proposition is a Primary Asset use; using the Software as one internal library among several (e.g., logging, UI components, data parsing) inside a product whose core value is unrelated to the Software is not. The test turns on whether the Software's functionality is the product's reason for existing — not on how much of the codebase it represents.

---

## 5. Commercial License Path

If your intended use exceeds the permitted boundaries of your FCL variant:

1. **Contact the Licensor:** Use the contact info provided in the license header.
2. **Negotiate:** Agree upon a separate Commercial License for your specific use case.
3. **Note:** The Fair Community Initiative (FCI) does not participate in these negotiations.

---

## 6. Internal Compliance Checklist

- [ ] Correct FCL variant and version identified.
- [ ] License text and copyright notices included in distribution.
- [ ] Hosted Service evaluation performed.
- [ ] Primary Asset analysis completed (for FCL-Standard).
- [ ] Release dates tracked (for FCL-Evolution).
- [ ] Legal review completed for commercial deployment.

---

**Fair Community Initiative** | *Stewardship through structure.* | 2026
