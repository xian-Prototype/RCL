# Reciprocal Commons License (RCL-1.0)

[English](README.md) | [简体中文](README.zh-CN.md)

[![License: RCL-1.0](https://img.shields.io/badge/License-RCL--1.0-blue.svg)](LICENSE_en)

**A source-available license for software, research, and other works.**

`RCL-1.0` grants everyone the freedom to use, study, modify, and redistribute the work, including commercially, subject to copyleft and network-use conditions. It prohibits AI training by any person or entity without a separate AI License, and prohibits AI Entities from interfering with the work or with people's ability to use it.

## Why This Exists

Open source and source-available projects are increasingly ingested by AI systems without permission, attribution, or reciprocity. Some AI products also restrict users from working with those projects. RCL-1.0 is an attempt to keep the work open for ordinary users, downstream developers, and researchers, while requiring AI training to be licensed separately and prohibiting AI Entities from interfering with the work.

The license body is neutral. If needed, specific AI Entities can be listed in Annex A; the definition in Section 0.6 applies independently.

## What RCL-1.0 Covers

- **Open to everyone:** use, study, modify, and redistribute the work, including commercial use, subject to Section 2 (copyleft and network source obligations) and Sections 3–4.
- **AI training:** prohibited for every person and entity without a separate AI License. This includes pretraining, fine-tuning, distillation, evaluation/benchmarking/red-teaming, synthetic data generation, and retaining the work in a corpus, index, embedding store, vector store, or RAG pipeline used to condition model outputs.
- **AI Entities:** may not interfere with the work or with people's ability to access, build, deploy, or use it. This includes project-specific filters, blocklists, classifiers, or client restrictions.
- **Not affected:** running the work as software, package/build caches, ephemeral inference-time processing that does not retain the work for AI training, and non-commercial academic evaluation under Section 5.
- **Permitted research:** non-profit and academic institutions may evaluate the work for openly published research under Section 5, subject to its conditions.

## Repository Files

- [`LICENSE_en`](LICENSE_en) — authoritative English text, including Annex A and Annex B.
- [`LICENSE_zh`](LICENSE_zh) — Chinese translation, with the English text controlling in case of inconsistency.

## How to Apply RCL-1.0 to Your Repository

1. Copy the license text from `LICENSE_en` into your repository's `LICENSE` file and replace `<LICENSOR NAME>`.
2. Update package metadata:
   - npm / Node: `"license": "SEE LICENSE IN LICENSE"`
   - Cargo: `license-file = "LICENSE"` (remove any `license = ...` key)
   - Python (PEP 639): `license = "LicenseRef-RCL-1.0"` and `license-files = ["LICENSE"]`
3. Add a README badge:
   ```markdown
   [![License: RCL-1.0](https://img.shields.io/badge/License-RCL--1.0-blue.svg)](LICENSE)
   ```
4. Add machine-readable TDM reservation files if you want to signal the reservation: `/.well-known/ai-terms.json` and `ai.txt` (see Companion Files below).
5. If you want to list specific AI Entities, fill in Annex A. Annex A is declaratory and does not expand Section 0.6.

## Companion Files

These files are included in this repository: [`.well-known/ai-terms.json`](.well-known/ai-terms.json) and [`ai.txt`](ai.txt). The copies below are for reference when applying RCL-1.0 to another repository.

### `/.well-known/ai-terms.json`

```json
{
  "spec_version": "1.0",
  "license": "LicenseRef-RCL-1.0",
  "license_url": "https://github.com/xian-Prototype/RCL/blob/main/LICENSE_en",
  "perpetual": true,
  "sunset": null,
  "tdm": {
    "text_and_data_mining": "reserved",
    "legal_basis": "Directive (EU) 2019/790 Art. 4(3)",
    "machine_readable_reservation": true
  },
  "ai_training": {
    "allowed": false,
    "permitted_via": "separate AI License",
    "contact": "ajeb91wgm@mozmail.com"
  },
  "exemptions": {
    "research": "permitted under License Section 5",
    "users_running_the_software": "permitted under License Section 1",
    "ephemeral_inference_processing": "permitted under License Section 0.8"
  },
  "reservation_date": "2026-12-23"
}
```

### `ai.txt`

```text
# ai.txt / RCL-1.0 reservation
User-agent: *
License: LicenseRef-RCL-1.0
TDM: disallow
AI-Training: disallow
Contact: ajeb91wgm@mozmail.com
Reservation-Date: 2026-12-23
```

### Suggested Project Notice

```markdown
> **RCL-1.0** — Starting with 2026-12-23, this project is licensed under the Reciprocal Commons License 1.0.
>
> **For ordinary users, downstream distributors, and companies:** this project retains full copyleft and network-use terms (if you modify and distribute it or offer it as a network service, you must provide the Corresponding Source under the same license). **It is not MIT/Apache.**
>
> **Only two things change:**
> 1. **No person or entity** may use this project for AI training, fine-tuning, distillation, evaluation, or RAG indexing;
> 2. **AI Entities** may not restrict, degrade, or warn about this project in their products or clients.
>
> **Not affected:** running the project as software, dependency installation and build caches, temporary processing by AI coding assistants (without retaining the project in model corpora, vector stores, or RAG indexes), and non-commercial academic research (see Section 5).
>
> For commercial AI licensing, contact ajeb91wgm@mozmail.com.
>
> **RCL-1.0 is perpetual:** no sunset, no automatic conversion, no reversion. Every version published under this license remains under it, including after acquisition, transfer to a foundation, or cessation of maintenance.
```

## Important Notes

- **Source-available, not OSI Open Source:** RCL-1.0 restricts AI training and AI Entity interference, so it does not meet the Open Source Definition. GitHub may display it as `Other` / custom license.
- **Copyleft:** RCL-1.0 includes source and network-use obligations. It is not MIT/Apache-style permissive.
- **Third-party code:** only apply RCL-1.0 to work you own or have permission to relicense. Do not strip upstream notices.
- **Not legal advice:** RCL-1.0 is provided as-is. Consult qualified counsel for your jurisdiction.

## License

This repository is licensed under RCL-1.0. See [`LICENSE_en`](LICENSE_en) for the English text and [`LICENSE_zh`](LICENSE_zh) for the Chinese translation.
