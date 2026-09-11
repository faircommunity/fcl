# Adopting the Fair Community License (FCL)

This guide explains how to properly adopt and apply a **Fair Community License (FCL)** variant to your project. The FCL family was designed to provide clarity, sustainability, and predictability. Correct adoption ensures those principles are preserved.

---

## 1. Step One: Choose the Right License Variant

Each FCL variant serves a different strategic purpose. Choose the one that best aligns with your project's goals and business model.

| If you are building… | And you want… | Use |
| :--- | :--- | :--- |
| **Core proprietary tech** | Maximum commercial protection | **FCL-Strict** |
| **A standalone product** | Balanced internal freedom + SaaS protection | **FCL-Standard** |
| **An SDK or library** | Broad adoption + anti-SaaS boundary | **FCL-Light** |
| **A universal standard** | Full permissive openness | **FCL-Open** |
| **Long-term public heritage** | Protection now, openness later | **FCL-Evolution** |

> **Recommendation:** If you are unsure, **FCL-Standard** is the recommended default for sustainable software.

---

## 2. Step Two: Add the License File

1. Copy the full legal text of your chosen FCL variant from the `licenses/` directory.
2. Create a file in your project's root named `LICENSE` or `LICENSE.md`.
3. Replace the bracketed placeholders with your specific information:
   * **`[YEAR]`**: The current year or range of years.
   * **`[AUTHOR_NAME]`**: Your name or your organization's legal name.
   * **`[CONTACT_EMAIL]`**: An email address for commercial licensing inquiries.
   * **`[JURISDICTION]`** *(optional, added in v1.1)*: If you want your license to state a governing law, complete the "Governing Law" section near the end of the license text (e.g., "the laws of the State of Delaware, USA"). If you leave it blank, the License simply does not select a governing law or venue — this is consistent with FCI's jurisdiction-neutral stance and is not required.

Example of the header:

```text
Copyright (c) 2026 Jane Doe
Contact: legal@janedoe.dev
```

## 3. Step Three: Declare the License in Your README

Clarity prevents confusion and builds trust with your community. Add a dedicated section in your `README.md`:

For Standard, Strict, or Light:

```text
## License

This project is licensed under the Fair Community License – Standard (FCL-Standard) v1.1.
See the [LICENSE](./LICENSE) file for details.
```

For Evolution:

```text
## License

This project is licensed under **FCL-Evolution v1.1**.
This version automatically converts to **FCL-Open** four (4) years after its Initial Public Release Date.
```

> v1.1 is the current recommended version for every variant (see [VERSION_HISTORY.md](./VERSION_HISTORY.md) for what changed). Projects that already adopted a v1.0 variant are unaffected — per FCI's non-retroactivity commitment, v1.0 remains valid and archived, and upgrading is always voluntary.

---

## 4. Migration and Versioning

If you decide to upgrade or change variants in the future:

* **No Retroactivity:** New licenses only apply to the versions released after the change. You cannot retroactively alter rights granted for past releases.
* **Tagging:** Clearly tag your releases (e.g., v1.2.0) and state the license applicable to that specific tag in your `CHANGELOG`.
* **Consistency:** Avoid mixing different FCL variants within the same version of a project.

---

## 5. Important Legal Notes

The **Fair Community Initiative (FCI)** acts as a steward for the license texts but:

* Does **not** provide legal advice or jurisdiction-specific guidance.
* Does **not** enforce licenses on behalf of third parties.
* Does **not** arbitrate disputes between licensors and licensees.

As the Licensor, you are responsible for your own enforcement and compliance strategy.

---

## 6. When Not to Use FCL

FCL may not be the right choice if:

* You require official OSI (Open Source Initiative) certification for all variants (only FCL-Open is intended to align with open-source principles).
* You do not intend to enforce any commercial or SaaS restrictions.
* You prefer a pure copyleft model (e.g., GPL).

---

**Fair Community Initiative** | *Stewardship through structure.* | 2026
