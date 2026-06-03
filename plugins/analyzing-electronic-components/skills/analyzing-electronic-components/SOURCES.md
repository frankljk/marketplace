# Source Policy (Electronic Component Source Credibility Standards)

## Source Hierarchy (Highest to Lowest Priority)

### 1. Manufacturer Primary Sources (HIGHEST PRIORITY)
- **Datasheet**: The authoritative source for all electrical and mechanical specifications
- **Ordering Information / Part Numbering Guide**: Defines the meaning of each character in the part number
- **Product Page Parameter Table**: Official specs from manufacturer website
- **PCN/PDN (Product Change/Discontinuation Notices)**: Critical for lifecycle status
- **Application Notes, Catalog/Selector Guide**: Additional context and usage guidance

### 2. Tier-1 Distributors (Secondary Sources)
Acceptable distributors:
- DigiKey, Mouser, Arrow, Avnet, Farnell, RS Components, TTI, Newark, Future Electronics

Use cases:
- Quick attribute cross-checking
- Availability and packaging information
- Price point references

**Important**: Treat distributor data as secondary—may lag behind datasheet revisions or contain aggregation errors.

### 3. Other Sources (DO NOT RELY FOR CONCLUSIONS)
- Community forums, blogs
- Scraped PDF repositories
- Repost/mirror sites
- Unverified third-party databases

**Rule**: Do not use these sources for final claims unless you can independently confirm with sources from tier 1 or 2.

## Citation Requirements (Traceability)

For each key claim, you MUST provide:
1. **URL**: Direct link to the source document or page
2. **Document/Page Title**: Full name of the document
3. **Specific Location**: 
   - For PDFs: Section name + page number (or table name)
   - For web pages: Section heading or table identifier

### Citation Format Example
```
[1] Texas Instruments: "LM358 Datasheet" (Rev. J, October 2023), Table 6.1 "Electrical Characteristics", Page 5
    URL: https://www.ti.com/lit/ds/symlink/lm358.pdf

[2] DigiKey Product Page: "LM358DR" Parameters Table
    URL: https://www.digikey.com/en/products/detail/...
```

## Handling Conflicts

When distributor attributes conflict with datasheet:
1. **Always prefer the datasheet**
2. **Explicitly state the conflict** in your response
3. Use this format:
   > "Distributor page shows [X], but datasheet revision [Y] shows [Z]; therefore, the conclusion is [Z]."

## Missing Information Protocol

If key documentation cannot be found:
1. State clearly: "Not found after searching [scope]"
2. List what was searched:
   - Manufacturer website
   - Major distributors checked
   - Search queries used
3. Provide risk assessment for proceeding without this information
