<div align="center">

# 🪪 Identity Document Dataset

[![Dataset Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com)
[![Documents](https://img.shields.io/badge/documents-4%20types-green.svg)](https://github.com)
[![License](https://img.shields.io/badge/license-Research%20Use-orange.svg)](https://github.com)
[![Country](https://img.shields.io/badge/country-India%20🇮🇳-red.svg)](https://github.com)

*A comprehensive dataset for training AI-based identity document data extraction models*

[Overview](#-overview) •
[Structure](#-dataset-structure) •
[Documents](#-supported-documents) •
[Fields](#-extracted-fields) •
[Usage](#-usage-guidelines)

---

</div>

## 📋 Overview

This dataset contains **Indian identity document images** with corresponding JSON annotations, specifically curated for training machine learning models in document data extraction tasks.

| 📊 Metric | Value |
|-----------|-------|
| Document Types | 4 |
| Training Split | 80% |
| Test Split | 20% |
| Annotation Format | JSON |

---

## 📁 Dataset Structure

```
dataset/
│
├── 📂 train/
│   ├── 🖼️ images/
│   │   ├── aadhaar/
│   │   ├── pan/
│   │   ├── passport/
│   │   └── driving_license/
│   ├── 📝 annotations/
│   │   ├── aadhaar/
│   │   ├── pan/
│   │   ├── passport/
│   │   └── driving_license/
│   └── 📄 annotations.json (consolidated)
│
├── 📂 test/
│   ├── 🖼️ images/
│   │   └── ... (same structure)
│   ├── 📝 annotations/
│   │   └── ... (same structure)
│   └── 📄 expected_outputs.json (consolidated)
│
├── 📄 manifest.json
└── 📖 README.md
```

---

## 🪪 Supported Documents

<table>
<tr>
<td align="center" width="25%">

### 🔵 Aadhaar Card
National ID by **UIDAI**

`XXXX XXXX 1234`

</td>
<td align="center" width="25%">

### 🟢 PAN Card
Tax ID by **Income Tax Dept**

`ABCDE1234F`

</td>
<td align="center" width="25%">

### 🔴 Passport
Travel Doc by **MEA**

`A1234567`

</td>
<td align="center" width="25%">

### 🟡 Driving License
Permit by **RTO**

`MH01-20201234567`

</td>
</tr>
</table>

---

## 📊 Extracted Fields

### 🔗 Common Fields (All Documents)

| Field | Description | Format | Example |
|:------|:------------|:-------|:--------|
| `document_type` | Type of document | String | `"Aadhaar"` |
| `first_name` | First name | UPPERCASE | `"RAHUL"` |
| `last_name` | Surname | UPPERCASE | `"SHARMA"` |
| `name` | Full name | UPPERCASE | `"RAHUL SHARMA"` |
| `date_of_birth` | Birth date | `YYYY-MM-DD` | `"1992-04-18"` |
| `gender` | Gender | `M` / `F` | `"M"` |
| `document_number` | Unique ID | String | varies |
| `address` | Address | String / null | varies |

### 📑 Document-Specific Fields

<details>
<summary><b>🔵 Aadhaar Card</b></summary>

| Field | Description |
|:------|:------------|
| `issuing_authority` | Always `"UIDAI"` |

> **Format:** `XXXX XXXX 1234` (masked for privacy)

</details>

<details>
<summary><b>🟢 PAN Card</b></summary>

| Field | Description |
|:------|:------------|
| `father_name` | Father's full name |

> **Format:** `ABCDE1234F`  
> ⚠️ **Note:** PAN cards do not contain address field

</details>

<details>
<summary><b>🔴 Passport</b></summary>

| Field | Description |
|:------|:------------|
| `place_of_birth` | City of birth |
| `place_of_issue` | Issuing city |
| `date_of_issue` | Issue date |
| `date_of_expiry` | Expiry date |
| `nationality` | Always `"INDIAN"` |

> **Format:** `A1234567`

</details>

<details>
<summary><b>🟡 Driving License</b></summary>

| Field | Description |
|:------|:------------|
| `rto_code` | RTO office code |
| `date_of_issue` | Issue date |
| `date_of_validity` | Validity end date |
| `vehicle_class` | List: `MCWG`, `LMV`, etc. |
| `blood_group` | Blood group |

> **Format:** `MH01-20201234567`

</details>

---

## 💾 Annotation Examples

<details>
<summary><b>🔵 Sample Aadhaar Annotation</b></summary>

```json
{
  "image_file": "example_aadhaar.jpg",
  "document_type": "Aadhaar",
  "first_name": "RAHUL",
  "last_name": "SHARMA",
  "name": "RAHUL SHARMA",
  "date_of_birth": "1992-04-18",
  "gender": "M",
  "document_number": "XXXX XXXX 1234",
  "address": "123, MG Road, Bengaluru, Karnataka - 560001",
  "issuing_authority": "UIDAI",
  "country": "India"
}
```

</details>

<details>
<summary><b>🟢 Sample PAN Annotation</b></summary>

```json
{
  "image_file": "example_pan.png",
  "document_type": "PAN",
  "first_name": "PRIYA",
  "last_name": "GUPTA",
  "name": "PRIYA GUPTA",
  "father_name": "RAJESH GUPTA",
  "date_of_birth": "1988-11-25",
  "gender": "F",
  "document_number": "ABCPG1234K",
  "address": null,
  "issuing_authority": "Income Tax Department, Government of India",
  "country": "India"
}
```

</details>

---

## 📏 Annotation Rules

| # | Rule |
|:-:|:-----|
| 1️⃣ | All names in **UPPERCASE** as they appear on documents |
| 2️⃣ | Dates follow **ISO 8601** format (`YYYY-MM-DD`) |
| 3️⃣ | Gender encoded as **single character**: `M` or `F` |
| 4️⃣ | Document numbers follow **official formats** |
| 5️⃣ | Addresses formatted as they appear on documents |
| 6️⃣ | **`null`** values for non-applicable fields |

---

## 🖼️ Data Sources

Images represent various **real-world conditions**:

- ☀️ Different lighting conditions
- 📐 Various angles and orientations
- 📊 Different image qualities
- 🔲 Partial occlusions

> 🔒 **Privacy:** All PII has been synthesized. No real personal data included.

---

## ⚠️ Known Limitations

| Limitation | Description |
|:-----------|:------------|
| 🔄 Synthetic | Annotations are synthetically generated |
| 🌐 Language | Currently supports **English only** |
| 📅 Versions | May not cover all historical document versions |
| 🗺️ Regional | Limited coverage of regional language documents |
| 📷 Quality | Some images may have lower quality |

---

## 📖 Usage Guidelines

```
┌─────────────────────────────────────────────────────────┐
│  ✅ DO                        │  ❌ DON'T                │
├─────────────────────────────────────────────────────────┤
│  Use train set for training   │  Use test data in train │
│  Use test set for evaluation  │  Mix train/test splits  │
│  Report metrics on test set   │  Cherry-pick results    │
│  Follow ethical guidelines    │  Use for malicious acts │
└─────────────────────────────────────────────────────────┘
```

---

## ⚖️ Ethical Considerations

<div align="center">

| 🔒 Anonymized Data | 🚫 No Real PII | ✅ Responsible Use |
|:------------------:|:--------------:|:------------------:|
| All data sanitized | Synthetic info | Comply with laws |

</div>

---

## 📜 Version History

| Version | Date | Description |
|:-------:|:----:|:------------|
| `v1.0.0` | 2026-01-22 | 🎉 Initial release |

---

<div align="center">

## 📬 Contact

For questions or issues, please contact the **dataset maintainers**.

---

Made with ❤️ by Twinkle Kaushik

</div>
