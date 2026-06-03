# Response Template (MANDATORY FORMAT)

Use this structure for all component research responses. This format ensures professional, auditable, and speculation-free answers.

---

## 1. Conclusion (1-3 Sentences)

Directly answer the user's question:
- "What is this / what's the difference / what does this suffix mean"
- Use clear language: "Confirmed: ..." or "Not found: ..."
- Do NOT use ambiguous or hedging language

**Example (English):**
> **Conclusion:** The difference between LM358ADR and LM358BIDR is the input offset voltage specification. The "A" grade has a maximum offset of 7mV, while the "B" grade has a tighter specification of 3mV maximum. Both use SOIC-8 package in tape and reel.

**Example (Chinese):**
> **结论：** LM358ADR 与 LM358BIDR 的区别在于输入失调电压规格。"A" 等级最大失调为 7mV，而 "B" 等级规格更严格，最大为 3mV。两者均采用 SOIC-8 封装，卷带包装。

---

## 2. Sources (Evidence Chain)

List all sources used, with full traceability:

```
[1] Manufacturer: Document Name / Version / Section / Page + URL
[2] (Optional) Distributor: Page Name + URL
```

If critical documentation is missing, state:
```
[!] Not Found: [What was searched] - Searched [scope], queries used: [list]
```

**Example:**
```
Sources:
[1] Texas Instruments: "LM358, LM358B, LM2904, LM2904B Datasheet" (SLOS068X, Rev. October 2023)
    - Table 6.1 "Electrical Characteristics", Page 5
    - URL: https://www.ti.com/lit/ds/symlink/lm358.pdf

[2] DigiKey: "LM358ADR" Product Page - Specifications Table
    - URL: https://www.digikey.com/en/products/detail/texas-instruments/LM358ADR/...

[!] Not Found: Manufacturer's Part Numbering Guide - Searched TI website, queries: "LM358 ordering information", "LM358 part numbering"
```

---

## 3. Part Number Breakdown

Break down the MPN into segments and explain each:

| Segment | Characters | Meaning | Source |
|---------|------------|---------|--------|
| Family | LM | TI linear product line | Datasheet p.1 |
| Device | 358 | Dual operational amplifier | Datasheet p.1 |
| Grade | A / B | Offset voltage grade | Datasheet Table 6.1 |
| Package | D | SOIC-8 | Ordering Info Table |
| Packaging | R | Tape and Reel | Ordering Info Table |

**For undefined segments:**
| Segment | Characters | Meaning | Source |
|---------|------------|---------|--------|
| Unknown | X | **Not defined** - Not found in manufacturer documentation | N/A |

---

## 4. Parameter Comparison (For Difference Questions)

Organize differences by category:

### Electrical Characteristics
| Parameter | Model A | Model B | Unit | Source |
|-----------|---------|---------|------|--------|
| Input Offset Voltage (max) | 7 | 3 | mV | Datasheet Table 6.1 |
| Input Bias Current (max) | 250 | 100 | nA | Datasheet Table 6.1 |

### Mechanical/Package
| Parameter | Model A | Model B | Source |
|-----------|---------|---------|--------|
| Package | SOIC-8 | SOIC-8 | Ordering Table |
| Reel Quantity | 2500 | 2500 | Ordering Table |

### Ratings & Environment
| Parameter | Model A | Model B | Source |
|-----------|---------|---------|--------|
| Operating Temp | -40 to +125°C | -40 to +125°C | Datasheet |
| AEC-Q100 | No | No | Datasheet |
| RoHS | Yes | Yes | Datasheet |

### Lifecycle/Compliance
| Item | Model A | Model B | Source |
|------|---------|---------|--------|
| Status | Active | Active | TI Website |
| PCN History | None | None | N/A |

---

## 5. Uncertainties and Next Steps

Clearly list what could NOT be confirmed and provide actionable next steps:

### Unconfirmed Items
- [ ] Item 1: [Description] - Reason: [Why not confirmed]
- [ ] Item 2: [Description] - Reason: [Why not confirmed]

### Recommended Next Steps
1. [Action 1]: e.g., "Request ordering guide from manufacturer"
2. [Action 2]: e.g., "Provide complete MPN including all suffixes"
3. [Action 3]: e.g., "Confirm manufacturer name (multiple vendors share similar codes)"

---

## Quick Reference: Status Indicators

Use these indicators for clarity:

| Indicator | Meaning |
|-----------|---------|
| ✓ Confirmed | Verified from primary source |
| △ Secondary | Based on distributor data (not manufacturer) |
| ✗ Not Found | Searched but documentation not located |
| ? Unknown | Insufficient information to determine |

---

## Language Adaptation Reminder

**CRITICAL**: The entire response must be in the same language as the user's question.
- Chinese question → Chinese response (including all table headers, labels, and explanations)
- English question → English response
- Other languages → Match accordingly
