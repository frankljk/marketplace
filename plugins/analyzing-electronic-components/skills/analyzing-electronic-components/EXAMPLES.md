# Worked Examples

This document provides example scenarios demonstrating how to properly research and respond to electronic component queries.

---

## Example 1: Single Part Number Lookup

### User Question (English)
> "What are the key parameters of the FQA90N15 MOSFET? How do I read the marking?"

### Expected Workflow

1. **Identify manufacturer and locate datasheet**
   - Search: `"FQA90N15" datasheet`
   - Identify: ON Semiconductor (formerly Fairchild)
   - Locate official datasheet PDF

2. **Extract key parameters from datasheet**
   - Absolute Maximum Ratings
   - Electrical Characteristics
   - Package information

3. **For marking/silk screen**
   - Only reference manufacturer's marking guide
   - If no marking guide exists, state: "Marking guide not found in official documentation"
   - Do NOT guess batch codes or date formats

### Example Response Structure

```
## Conclusion
The FQA90N15 is an N-channel power MOSFET from ON Semiconductor with VDS=150V, ID=90A, RDS(on)=18mΩ typical. Package is TO-3P (TO-247).

## Sources
[1] ON Semiconductor: "FQA90N15 Datasheet" (Rev. C, June 2014)
    - Table 2 "Electrical Characteristics", Page 2
    - URL: https://www.onsemi.com/pdf/datasheet/fqa90n15-d.pdf

[!] Not Found: Official marking/date code guide for this device

## Key Parameters
| Parameter | Value | Condition | Source |
|-----------|-------|-----------|--------|
| VDS | 150V | - | Datasheet p.1 |
| ID (continuous) | 90A | TC=25°C | Datasheet p.1 |
| RDS(on) max | 23mΩ | VGS=10V, ID=45A | Datasheet p.2 |
| Package | TO-3P | - | Datasheet p.1 |

## Part Number Breakdown
| Segment | Meaning | Source |
|---------|---------|--------|
| FQA | Package prefix (TO-3P) | ON Semi naming convention |
| 90 | Current rating (90A) | Datasheet |
| N | N-channel | Datasheet |
| 15 | Voltage (150V) | Datasheet |

## Uncertainties
- Marking/date code format: Not found in official documentation. Contact ON Semiconductor for marking guide.
```

---

## Example 2: Two Part Number Difference Comparison

### User Question (Chinese)
> "AZ431AN-ATRG1 和 AZ431AN-ATRE1 一样吗？差异是什么？"

### Expected Workflow

1. **Find ordering information/part numbering guide**
   - Search: `"AZ431" "ordering information"` or `"part numbering"`
   - Identify manufacturer: Diodes Incorporated

2. **Decode suffix differences using naming table**
   - Identify what "G1" vs "E1" means in the naming convention

3. **Verify with datasheet ordering table**
   - Confirm package, reel quantity, grade alignment

### Example Response Structure (Chinese)

```
## 结论
AZ431AN-ATRG1 和 AZ431AN-ATRE1 的唯一区别是卷带数量：G1 表示 3000 颗/卷，E1 表示 1000 颗/卷。电气参数、封装、温度等级完全相同。

## 证据链
[1] Diodes Incorporated: "AZ431 Datasheet" (DS41005 Rev. 4)
    - Page 6 "Ordering Information"
    - URL: https://www.diodes.com/assets/Datasheets/AZ431.pdf

## 型号拆解
| 段 | 字符 | 含义 | 来源 |
|----|------|------|------|
| 系列 | AZ431 | 可调精密并联稳压器 | 规格书 p.1 |
| 精度 | A | A级精度 (±0.5%) | 规格书 p.1 |
| 封装 | N | SOT-23 | 规格书 p.6 |
| 无铅 | -A | 无铅版本 | 订购信息表 |
| 包装 | TR | 卷带 | 订购信息表 |
| 卷带数量 | G1/E1 | G1=3000, E1=1000 | 订购信息表 |

## 参数对比
### 电气参数
| 参数 | AZ431AN-ATRG1 | AZ431AN-ATRE1 | 来源 |
|------|---------------|---------------|------|
| 参考电压 | 2.495V ±0.5% | 2.495V ±0.5% | 规格书 |
| 阴极电流 | 1-100mA | 1-100mA | 规格书 |

### 机械/封装
| 参数 | AZ431AN-ATRG1 | AZ431AN-ATRE1 | 来源 |
|------|---------------|---------------|------|
| 封装 | SOT-23 | SOT-23 | 规格书 |
| 卷带数量 | **3000 pcs** | **1000 pcs** | 订购信息 |

### 环境/等级
两型号完全相同：工作温度 -40°C 至 +125°C，RoHS 合规。

## 不确定项
无 - 所有信息已从厂商规格书确认。
```

---

## Example 3: Datasheet Not Found - Fallback Strategy

### User Question
> "某个小厂电阻 X1Y2Z3，找不到规格书，怎么判断参数？"

### Expected Workflow

1. **Attempt primary source search**
   - Search manufacturer website
   - Search exact MPN with "datasheet"
   - Document search attempts

2. **Fallback to Tier-1 distributors (secondary sources)**
   - Check DigiKey, Mouser, etc.
   - Extract available parameters
   - Clearly mark as secondary source

3. **Provide risk assessment**

### Example Response Structure

```
## Conclusion
Official datasheet for "X1Y2Z3" was not found. Partial specifications retrieved from distributor sources (secondary). **Use with caution** - parameters may not reflect latest revisions.

## Sources
[!] Not Found: Manufacturer datasheet
    - Searched: Google, manufacturer website (if identifiable)
    - Queries: "X1Y2Z3 datasheet", "X1Y2Z3 specifications"

[2] DigiKey Product Page (Secondary Source)
    - URL: https://www.digikey.com/...
    - Note: Distributor data may lag behind manufacturer updates

## Available Parameters (Secondary Source)
| Parameter | Value | Confidence | Source |
|-----------|-------|------------|--------|
| Resistance | 10kΩ | △ Secondary | DigiKey |
| Tolerance | ±1% | △ Secondary | DigiKey |
| Power | 0.125W | △ Secondary | DigiKey |
| Package | 0402 | △ Secondary | DigiKey |

## Risk Assessment
⚠️ **High Risk**: Without manufacturer datasheet:
- Tolerance grades may vary by batch
- Temperature coefficient unknown
- Derating curves unavailable
- No PCN/obsolescence visibility

## Recommended Next Steps
1. Contact the component supplier directly for official documentation
2. Request Certificate of Conformance (CoC) with purchase
3. Consider using an equivalent from a major manufacturer with full documentation
4. If for production use, perform incoming inspection to verify parameters
```

---

## Key Takeaways

1. **Always start with manufacturer sources** - Distributors are backup only
2. **Document everything** - Every claim needs a source trail
3. **Clearly mark uncertainties** - Use status indicators (✓, △, ✗, ?)
4. **Never guess** - If not documented, say "Not found"
5. **Match user's language** - Respond in the same language as the question
6. **Provide actionable next steps** - Don't leave the user hanging
