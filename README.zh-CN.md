# 互惠公共许可证（RCL-1.0）

[English](README.md) | **简体中文**

[![License: RCL-1.0](https://img.shields.io/badge/License-RCL--1.0-blue.svg)](LICENSE_zh)

**面向软件、研究及其他作品的源码可见许可证。**

`RCL-1.0` 授予所有人使用、研究、修改和再分发本作品的自由，包括商业用途，但须遵守 Copyleft 和网络使用条件。它禁止任何个人或实体在未取得单独 AI 许可证的情况下进行 AI 训练，并禁止 AI 实体干扰本作品或干扰他人使用本作品。

## 为什么需要这份许可证

开源和源码可见项目正越来越多地被 AI 系统未经许可、未署名、无回馈地摄取。一些 AI 产品还会限制用户使用这些项目。RCL-1.0 试图让本作品继续对普通用户、下游开发者和研究者开放，同时要求 AI 训练单独取得许可，并禁止 AI 实体干扰本作品。

许可证正文保持中性。如有需要，可以在附件 A 中列明特定 AI 实体；第 0.6 条的定义独立适用。

## RCL-1.0 覆盖什么

- **对所有人开放：** 使用、研究、修改和再分发本作品，包括商业用途，但须遵守第 2 条（Copyleft 与网络源码义务）和第 3–4 条。
- **AI 训练：** 任何人或实体未经单独 AI 许可证不得进行。包括预训练、微调、蒸馏、评测/基准测试/红队测试、生成合成数据，以及将本作品保留在用于条件化模型输出的语料库、索引、嵌入存储、向量存储或 RAG 流水线中。
- **AI 实体：** 不得干扰本作品，也不得干扰他人访问、构建、部署或使用本作品，包括专门针对本项目的过滤器、黑名单、分类器或客户端限制。
- **不受影响：** 将本作品作为软件运行、包管理器/构建缓存、不保留本作品用于 AI 训练的临时推理时处理，以及第 5 条允许的非商业学术评测。
- **允许的研究：** 非营利和学术机构可以依第 5 条为公开发表的研究评测本作品，但须满足其条件。

## 仓库文件

- [`LICENSE_en`](LICENSE_en) — 英文正式文本，包含附件 A 和附件 B。
- [`LICENSE_zh`](LICENSE_zh) — 中文译本；如中英文文本不一致，以英文文本为准。

## 如何将 RCL-1.0 应用到你的仓库

1. 将 `LICENSE_en` 中的许可证正文复制到你的 `LICENSE` 文件，并替换 `<许可方名称>`。
2. 更新包元数据：
   - npm / Node：`"license": "SEE LICENSE IN LICENSE"`
   - Cargo：`license-file = "LICENSE"`（移除任何 `license = ...` 字段）
   - Python（PEP 639）：`license = "LicenseRef-RCL-1.0"` 和 `license-files = ["LICENSE"]`
3. 添加 README 徽章：
   ```markdown
   [![License: RCL-1.0](https://img.shields.io/badge/License-RCL--1.0-blue.svg)](LICENSE)
   ```
4. 如需表明文本与数据挖掘保留，添加机器可读文件：`/.well-known/ai-terms.json` 和 `ai.txt`（参见下方配套文件）。
5. 如需列明特定 AI 实体，填写附件 A。附件 A 为宣示性，不扩大第 0.6 条。

## 配套文件

本仓库已包含以下文件：[`.well-known/ai-terms.json`](.well-known/ai-terms.json) 和 [`ai.txt`](ai.txt)。下方副本供将 RCL-1.0 应用到其他仓库时参考。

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

### 建议的项目声明

```markdown
> **RCL-1.0** — 自 2026-12-23 起，本项目采用 Reciprocal Commons License 1.0。
>
> **对普通用户、下游分发者、商业公司：** 本项目保留完整 copyleft 与网络条款
> （修改后分发或以网络服务提供，须按同许可提供对应源码），**不是 MIT/Apache**。
>
> **变更的只有两件事：**
> 1. **任何人**（不限于公司）不得用本项目做 AI 训练、微调、蒸馏、评测或 RAG 索引；
> 2. **AI 实体**不得在自己的产品或客户端中对本项目设置限制、降级或警告。
>
> **不受影响：** 把本项目当软件正常运行、依赖安装与构建缓存、用 AI 编程助手
> 临时处理本项目（不把本项目保留进模型语料、向量库或 RAG 索引）、学术非商业研究（见第 5 条）。
>
> 商业 AI 授权请联系 ajeb91wgm@mozmail.com。
>
> **RCL-1.0 是永久性的**：没有日落条款，没有自动转换，没有回退。
> 依据本许可发布的每一个版本，永久受本许可约束，包括在项目被收购、
> 转交基金会或停止维护之后。
```

## 重要说明

- **源码可见，不是 OSI 开源：** RCL-1.0 限制 AI 训练和 AI 实体干扰，因此不符合《开源定义》。GitHub 可能将其显示为 `Other` 或自定义许可证。
- **Copyleft：** RCL-1.0 包含源码提供和网络使用义务，不是 MIT/Apache 式的宽松许可证。
- **第三方代码：** 仅对你拥有版权或有权再许可的作品适用 RCL-1.0。不要移除上游声明。
- **非法律意见：** RCL-1.0 按现状提供。如需要正式法律意见，请咨询你所在法域的执业律师。

## 许可证

本仓库依 RCL-1.0 授权。英文文本见 [`LICENSE_en`](LICENSE_en)，中文译本见 [`LICENSE_zh`](LICENSE_zh)。
