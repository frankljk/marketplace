# Part Number Naming Rules Playbook

## Overview
This guide explains how to find and decode manufacturer part numbering conventions for electronic components. Understanding naming rules is essential for:
- Decoding suffix meanings
- Comparing similar part numbers
- Identifying the exact variant needed

## Keywords to Search For

### English Keywords
- "Part Numbering"
- "Ordering Information"
- "Order Code"
- "How to Order"
- "Marking"
- "Suffix"
- "Packaging"
- "Tape and Reel"
- "Part Number Structure"
- "Ordering Guide"

### Chinese Keywords (for Asian manufacturers)
- "订购信息" (Ordering Information)
- "型号命名" (Part Number Naming)
- "命名规则" (Naming Rules)
- "订货代码" (Order Code)
- "后缀含义" (Suffix Meaning)
- "包装方式/卷带" (Packaging/Tape and Reel)

## Typical Locations in Datasheets

### Front Pages
- Often in the first 1-3 pages
- Look for "Ordering Guide" or "Order Information" section
- May be combined with the features/applications section

### Last Pages
- "Packaging Information" section
- "Orderable Part Numbers" table
- "Tape and Reel Specifications"

### Middle Sections
- Tables titled "Ordering Information" or "How to Order"
- Part number breakdown diagrams
- Character-by-character explanation tables

## Interpretation Discipline

### STRICT RULES
1. **Only map characters/blocks that the manufacturer explicitly defines**
2. **If a character position is not defined, mark it as "Not defined/Not found"**
3. **Never assume meanings from similar manufacturers' conventions**

### Two-Step Verification for Suffix Differences
When two MPNs differ by one suffix:

**Step 1**: Identify that suffix in the naming table
- Find the exact character position
- Read the manufacturer's definition

**Step 2**: Cross-check with ordering table line items
- Verify package matches
- Confirm reel quantity
- Check grade/rating alignment

## Common Suffix Categories

> **WARNING**: Do NOT assume these meanings without manufacturer confirmation. Each vendor has unique conventions.

### Packaging Suffixes (Common Examples)
| Pattern | Possible Meaning |
|---------|------------------|
| -TR, /TR | Tape and Reel |
| -CT, /CT | Cut Tape |
| -TU, /TU | Tube |
| -BU, /BU | Bulk |
| -RL | Reel (alternate) |

### Grade Suffixes (Common Examples)
| Pattern | Possible Meaning |
|---------|------------------|
| -I, /I | Industrial (-40°C to +85°C) |
| -E, /E | Extended (-40°C to +105°C) |
| -A, -Q | Automotive/AEC-Q qualified |
| -M | Military grade |
| -C | Commercial (0°C to +70°C) |

### Environmental Compliance Suffixes
| Pattern | Possible Meaning |
|---------|------------------|
| -E3, /E3 | RoHS compliant |
| -LF | Lead-free |
| -G | Green/Halogen-free |
| -PBF | Pb-Free |

### Tolerance/Accuracy Suffixes (Passives)
| Pattern | Possible Meaning |
|---------|------------------|
| J | ±5% |
| K | ±10% |
| M | ±20% |
| F | ±1% |
| D | ±0.5% |
| C | ±0.25% |
| B | ±0.1% |

## Decoding Workflow

```
1. Extract full part number → preserve exact case/punctuation
2. Search for manufacturer naming guide
3. Break down part number into segments
4. Map each segment to manufacturer's definition
5. Flag any undefined segments
6. Cross-reference with ordering table
7. Document all sources
```

## Knowledge Base 辅助
使用 `knowledge_search` 工具搜索已知型号的命名规则信息，
可用于快速获取常见命名模式。

## Example: Decoding a Typical Part Number

Given: **LM358ADR**

Breakdown attempt (must verify with TI documentation):
```
LM      → Product family prefix
358     → Device number
A       → Device grade (verify in datasheet)
D       → Package type (verify: SOIC?)
R       → Packaging (verify: Tape and Reel?)
```

**Required verification**: Each segment must be confirmed against TI's official ordering information before stating as fact.
