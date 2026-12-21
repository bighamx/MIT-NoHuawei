# Selective Freedom License (SFL) v2.0

[![License: SFL-2.0](https://img.shields.io/badge/License-SFL--2.0-blue.svg)](./LICENSE)

参考许可证 / Referenced license: [![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

[English](#english) | [中文](#中文) | [中文参考译本](./LICENSE-CN.md) | [MITNC compatibility](./COMPATIBILITY.md)

## English

SFL v2.0 is a source-available license with MIT-style permissions for use, modification, redistribution, sublicensing, and commercial use, excluding **Huawei** and **Anthropic** as defined in [LICENSE](./LICENSE). Entity restrictions mean it does not meet the OSI Open Source Definition.

### What changed in v2.0

- Preserves the Huawei exclusions from v1.0 and adds Anthropic, its controlled affiliates, personnel acting on its behalf, and systems operating for its benefit.
- Covers software, research, prose, documentation, datasets, weights, prompts, configurations, and benchmarks.
- Reserves rights against excluded entities for crawling, text and data mining, training, distillation, evaluation, and other uses.
- Requires the entity definitions and exclusions to follow redistributions, sublicenses, and derivatives, including derived datasets and trained weights, within the scope of the licensed rights.
- Clarifies public hosting and independent users' choice of tools. Tool use does not grant excluded entities rights to retain or exploit the work.
- Protects compliant downstream recipients and provides reinstatement for non-excluded licensees curing an unintentional breach within 30 days of written notice.
- Adds an express combination permission for MITNC-1.0 material while retaining both licenses for their respective material.

### Using the license

1. Copy [LICENSE](./LICENSE) into your project. Replace `Copyright (c) 2026 chuckie` with the appropriate year and copyright holder for your own work. Preserve third-party notices.
2. Add this notice to your README or source headers:

```text
SPDX-License-Identifier: LicenseRef-SFL-2.0
Licensed under the Selective Freedom License (SFL) v2.0.
See LICENSE for the complete terms, including the Huawei and
Anthropic exclusions and downstream preservation requirements.
```

3. Include the complete license with distributions. For MITNC-covered material, also retain its original copyright and permission notices and full MITNC license.

Package metadata examples:

```json
{ "license": "SEE LICENSE IN LICENSE" }
```

```toml
# Cargo.toml: use license-file instead of a license key
license-file = "LICENSE"
```

```toml
# pyproject.toml, where PEP 639 metadata is supported
license = "LicenseRef-SFL-2.0"
license-files = ["LICENSE"]
```

### Compatibility and versioning

“Compatible” means permission to combine and distribute materials while satisfying both sets of terms. It does not permit replacing another author's MITNC license with SFL or removing either exclusion. See [COMPATIBILITY.md](./COMPATIBILITY.md) and LICENSE Section 4.4. This is not an MITNC “OR SFL” dual license.

Only apply v2.0 to material you own or have authority to relicense. Publication, forking, or linking to this repository does not automatically upgrade an existing project. Previously granted permissions for earlier copies remain governed by their original terms. The original [v1.0 English license](./versions/1.0/LICENSE) and [Chinese translation](./versions/1.0/LICENSE-CN.md) remain available. Existing entries in [PROJECTS.md](./PROJECTS.md) are historical adoption records unless explicitly updated.

### Attribution and license of this repository

The Anthropic-related design and combination review reference [The Shop's MITNC-1.0](https://github.com/the-shop/mitnc/tree/c60939f0d38bcd3368c16680de33d2cf96adb87a), Copyright (c) 2026 The Shop. SFL is a separate license; no endorsement by The Shop is claimed.

This repository uses SFL v2.0, except that the license templates themselves ([LICENSE](./LICENSE), [LICENSE-CN.md](./LICENSE-CN.md), and their archived v1.0 counterparts) remain available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for reuse and adaptation with attribution. This template permission does not relicense software to which a template is applied. Credit the SFL template to chuckie / bighamx and identify changes when adapting its text.

## 中文

**选择性自由许可证 SFL v2.0** 为源代码可用许可证，提供类似 MIT 的使用、修改、分发、再许可及商业使用权限，但明确排除 [LICENSE](./LICENSE) 定义的**华为及 Anthropic**。由于限制特定实体，本许可证不符合 OSI 开源定义。

### v2.0 的变更

- 保留 v1.0 的华为排除范围；新增 Anthropic、受控关联机构、代表其行事的人员及为其利益运行的系统。
- 作品范围扩展至研究、文字、文档、数据集、权重、提示词、配置及基准测试。
- 针对限制实体保留爬取、文本与数据挖掘、训练、蒸馏、评测等用途的权利。
- 要求限制实体定义和排除条款随再分发、再许可及衍生作品继续传递，包括在获许可权利范围内的衍生数据集与训练权重。
- 明确公开托管本身不构成违约，独立用户可选择自己的工具，但不因此授予限制实体保留或利用作品的权利。
- 保护合规下游接收者；非限制实体的被许可人可在收到非故意违约书面通知后 30 日内完成补救并恢复权利。
- 明确允许与 MITNC-1.0 材料组合分发，前提是对各自材料保留并同时遵守两套许可证。

### 使用方法

1. 将英文 [LICENSE](./LICENSE) 复制到项目根目录，把版权行中的年份和姓名改为你自己作品的实际信息，并保留第三方声明。
2. 在 README 或源码头部使用上方的许可证声明和元数据示例。自定义标识符为 `LicenseRef-SFL-2.0`。
3. 分发时附带完整许可证；如包含 MITNC 材料，另须保留其原始版权、许可声明及完整 MITNC 许可证。

[LICENSE-CN.md](./LICENSE-CN.md) 为中文参考译本，条款以英文 LICENSE 为准。

### 兼容、升级与历史版本

此处“兼容”指允许在同时满足两套条款的情况下组合分发，不表示可以把其他作者的 MITNC 材料直接改标为 SFL、删除任一排除条款，或允许接收者在两套许可证之间任选其一。详见 [兼容性核对](./COMPATIBILITY.md) 及第 4.4 节。

仅可对你拥有版权或获准重新授权的材料采用 v2.0。发布新版、Fork 或链接到本仓库不会自动升级已有项目，也不撤销旧副本此前已获授的许可。旧版 [英文许可证](./versions/1.0/LICENSE) 和 [中文译本](./versions/1.0/LICENSE-CN.md) 继续保留。[项目列表](./PROJECTS.md) 的历史采用记录只有经明确核对后才更新。

### 来源与本仓库许可

Anthropic 相关设计及兼容性核对参考 The Shop 的 MITNC-1.0（来源与版权见上方英文说明）；SFL 是独立许可证，不代表获得 The Shop 背书。

本仓库采用 SFL v2.0；许可证模板本身（英文、中文及归档的 v1.0 模板）继续按 CC BY 4.0 提供，以便署名复用及改编。模板的复用许可不会重新授权采用模板的软件。改编模板时请注明来源 chuckie / bighamx 及所作修改。
