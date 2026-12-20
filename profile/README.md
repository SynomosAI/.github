<div align="center">
  <img src="assets/synomosai-banner.svg" alt="SynomosAI — Human &amp; AI, Living and Evolving Together. 人与 AI，共生共进。 Symbiosis · Governance · Co-evolution" width="100%">
</div>

# SynomosAI · 诺莫斯 AI

**Human & AI, Living and Evolving Together.**  
**人与 AI，共生共进。**

**品牌哲学**：`Symbiosis · Governance · Co-evolution` / 共生 · 共治 · 共进化  
**工程支柱**：`Identity · Traceability · Governance · Symbiosis` / 身份 · 溯源 · 治理 · 共生

[English version](https://github.com/SynomosAI/.github/blob/main/README.en.md) · [LGD Lab](https://synomosai.github.io/lgd-lab/) · [Open Review Bench](https://github.com/SynomosAI/open-review-bench) · [Skill Ecosystem](https://github.com/SynomosAI/synomosai-skills)

> 人类不应该只是 AI 的使用者，AI 也不应该只是人的工具。  
> 未来应该是在人类价值、共同规则和责任边界下，形成能够长期协作的共生社会。  
> — 这套方向，也作为 XLGD · LGD · UIBC · AITB · ORB · SynomosAI 生态的共同底稿。

---

## 从这里开始 · Choose a path

| 我想… | 去哪里 | 你会看到 |
|---|---|---|
| 看一个能跑起来的 assurance lab | **[LGD Lab ↗](https://synomosai.github.io/lgd-lab/)** · [repo](https://github.com/SynomosAI/lgd-lab) | 公开预览：四值判定、证据等级、Reliance Record、报告库与边界 |
| 读理论 / 挑战理论 | [traceability-audit](https://github.com/SynomosAI/traceability-audit) · [LGD 全程治理论](https://github.com/zhaoxinghua09-cell/lgd-theory) | 身份、溯源、治理、共生的理论站位；概念 DOI |
| 试一个开放式评审台 | [open-review-bench](https://github.com/SynomosAI/open-review-bench) | a bench, not a body：可复跑评审、九席视角、缺口卡 |
| 拿工具 / Agent Skills | [synomosai-gov-tooling](https://github.com/SynomosAI/synomosai-gov-tooling) · [synomosai-skills](https://github.com/SynomosAI/synomosai-skills) | 治理工具、MCP / OpenAPI、可安装技能目录 |
| 找组织入口 / AI 可读索引 | [`SynomosAI/.github`](https://github.com/SynomosAI/.github) | 本页、安全策略、[llms.txt](https://github.com/SynomosAI/.github/blob/main/llms.txt)、[AGENTS.md](https://github.com/SynomosAI/.github/blob/main/AGENTS.md) |

---

## 我们正在做什么

**一套围绕「注册表 · 证据 · 门禁（registry, evidence, gates）」的 AI 全生命周期治理工程体系。**

品牌三词给出 posture；四个支柱给出工程接口：

| 工作支柱 | 要回答的问题 | 方向 / 代表仓库 |
|---|---|---|
| **Identity 身份** | 谁在行动？身份与权限是否分开？ | `synomosai-gov-tooling` · AI passport / identity specs |
| **Traceability 溯源** | 这条事实链能不能复原？谁、何时、改了什么？ | `traceability-audit` · `traceability-audit-team` · `audit-trail-keeper` |
| **Governance 治理** | 证据等不够时，能不能行动？谁有权放行？ | `SynomosAI/lgd-lab` · `ai-governance-audit-chain` · `human-oversight-gate` |
| **Symbiosis 共生** | 人与 AI 如何长期协作、互相审查、共同进化？ | `open-review-bench` · `synomosai-skills` · `ai-grader` |

**品牌三词怎么落到工作里**

- **Symbiosis / 共生**：不是把人当“训练数据源”，也不是把 AI 当一般工具；用公开评审、人的 counter-sign 与可携带的证据合作。
- **Governance / 共治**：有籍、有证、有门禁；**注册 ≠ 授权，签名 ≠ 事实，缺证不判过**。
- **Co-evolution / 共进化**：版本、有效期、`STALE`、重评、撤回与争议都留在记录里；结论会被新证据改写，但历史不静默删除。

---

## 新入口：LGD Lab

**Open AI Trust Laboratory · Test · Verify · Trust**  
一个公开的 evidence workbench：不只给分数，还把“这个结论能不能依赖、何时依赖、依赖到哪”写成可复核的字段。

- **四值**：`ALLOW / REFUSE / NOT EVALUABLE / STALE`（顺序 `REFUSE > NOT EVALUABLE > STALE > ALLOW`）
- **证据等级**：E0–E4 按独立性分级；same-operator 自跑不能写成独立复核
- **范围与时间**：scope、`as_of`、`valid_until`、撤回 / 替代 / 争议进入记录
- **负控 first**：仪器先证明会红；AITB selftest 的 3 个 expected-FAIL 会被记录
- **当前公开数据**（2026-12-20）：12 个测试文件、99 tests passed；1 次内部 self-use；**外部独立验证 / 采用 = 0**
- 明确边界：**不是认证机构、不是独立第三方、不是服务或生产多租户沙箱**；当前签名是公开 demo key

**Links**：[站点](https://synomosai.github.io/lgd-lab/) · [代码](https://github.com/SynomosAI/lgd-lab) · [组织文化纲领 v0.1](https://github.com/SynomosAI/lgd-lab/blob/main/docs/LGD-LAB-ORGANIZATIONAL-CULTURE-20261220.md) · [竞品与准确度报告 v2](https://github.com/SynomosAI/lgd-lab/blob/main/docs/LGD-LAB-COMPETITIVE-REPORT-20261220.md)

---

## Core 5 · 治理线入口

| 层 | 仓 | 说明 |
|---|---|---|
| **理论 Theory** | [`zhaoxinghua09-cell/lgd-theory`](https://github.com/zhaoxinghua09-cell/lgd-theory) | LGD 全程治理论 · 规范文本保留所有权利 · concept DOI `10.5281/zenodo.22456647` |
| **协议 Protocol** | [`zhaoxinghua09-cell/uibc-core`](https://github.com/zhaoxinghua09-cell/uibc-core) | 参考实现 + 一致性测试（代码 Apache-2.0） |
| **验证 Verification** | [`zhaoxinghua09-cell/silent-failure-catalog`](https://github.com/zhaoxinghua09-cell/silent-failure-catalog) · [`zhaoxinghua09-cell/assayance`](https://github.com/zhaoxinghua09-cell/assayance) | silent-failure 目录 · 判定“一个检查是不是检查”的元方法 |
| **入口 Entry** | [`zhaoxinghua09-cell/LGD`](https://github.com/zhaoxinghua09-cell/LGD) | 公开入口与贡献体系：RUN IT / BREAK IT / BUILD IT |
| **评审 Bench** | [`SynomosAI/open-review-bench`](https://github.com/SynomosAI/open-review-bench) | 可复跑、可复算的评审台；缺口写成卡片，签名必须是人 |

> 理论 / 协议 / 验证 / 入口的旧仓仍在 `zhaoxinghua09-cell` 名下；`SynomosAI` 这边承载评审台与 LGD Lab，并继续把入口收拢到组织主页。

---

## 技能与工具生态

- **技能全景**：[`SynomosAI/synomosai-skills`](https://github.com/SynomosAI/synomosai-skills) — Agent Skills（`SKILL.md` 约定）
- **治理链**：`ai-governance-audit-chain` · `audit-trail-keeper` · `human-oversight-gate` · `publish-quality-gate` · `regulatory-review-planner`
- **质量门**：`research-quality-gate` · `code-review-standard` · `continuous-test-review-loop` · `academic-pre-review-committee` · `autoreview`
- **评估 / 认知**：`ai-grader` · `premise-and-config-audit` · `traceability-audit-team`
- **治理工具**：[`SynomosAI/synomosai-gov-tooling`](https://github.com/SynomosAI/synomosai-gov-tooling)（MCP Server + OpenAPI 治理 API）

## 我们怎样工作（文化摘要）

**准确先于好看 · 注册不等于授权 · 独立性要有名字 · 边界是产品的一部分 · 机器执行，人类负责 · 公开可查，隐私先行 · 可争、可改、可复用。**

- 没有证据的能力，不写成通过；判不了，就写 `NOT EVALUABLE`。
- 公开报告旁边要有 `does not prove` / `not a certification`；数字带日期、来源和限制。
- AI 可以起草、跑测、找错、路由，**不能替人类签字、不能当独立 witness、不能做最终放行**。
- 发现错误要可公开更正；保留历史，不静默删除。

更长的工作底稿：[LGD Lab / SynomosAI 组织文化纲领 v0.1](https://github.com/SynomosAI/lgd-lab/blob/main/docs/LGD-LAB-ORGANIZATIONAL-CULTURE-20261220.md)。

---

## 边界（请先读）

- **不是认证机构 / 认可实验室**，不发合格证，不代表任何标准组织。
- **不是独立第三方**；LGD Lab 目前所有样例 receipt 都是 same-operator，外部独立验证 = 0。
- **不是商业服务承诺**；本文是理论站位与工具化探索，不是已商业化交付或已服务特定客户的声明。
- 文中涉及 ISO/IEC 42001、NIST AI RMF、GB/Z 185、EU AI Act 等外部标准的转述为公开资料，正式引用前请**独立核实**。
- API、授权码、形象大使等仍是 roadmap 事项；未上线内容不当既成事实。
- 公开 demo key 的 seed 在 `SynomosAI/lgd-lab` 仓库里，任何人可签；它是原型，不是身份、信任锚或授权。

## 本仓库结构

`SynomosAI/.github` 是组织级配置与门面仓（GitHub 约定名称，组织首页显示 `profile/README.md`）：

- `profile/README.md` — 组织首页展示（与根 `README.md` 同步）
- `profile/assets/synomosai-banner.svg` — 组织主页品牌 banner
- `SECURITY.md` — 组织级安全策略
- `CODEOWNERS` — 代码审查所有者
- `llms.txt` / `llms-full.txt` / `AGENTS.md` / `README.en.md` — AI 可发现性与英文索引
- `LICENSE-CONTENT` — 内容许可（ARR + 注明出处可引用）

## 许可与安全

- 本仓库内容采用「保留所有权利（All Rights Reserved）+ 注明出处可引用」，详见 [LICENSE-CONTENT](https://github.com/SynomosAI/.github/blob/main/LICENSE-CONTENT)；各代码仓许可以其仓内 LICENSE 为准。
- 报告安全问题请看 [SECURITY.md](https://github.com/SynomosAI/.github/blob/main/SECURITY.md)；贡献说明见各代码仓的贡献指南。
- 版权、权属声明与引用格式见下方；它只由维护者变更。

### 权属宣告（照抄《LGD 对外表述规范》v1.4 §3.2）

```
© 2026 赵兴华 / Steven Zhao·China (ORCID 0009-0001-0512-1237). All rights reserved.
理论署名 (attribution) : LGD（Lifecycle Governance Doctrine / 全程治理论）— SynomosAI initiative
名称状态 (name status)  : "SynomosAI" / "MedXpert" — 未申请实体注册、未申请商标注册
                        (not a registered legal entity; no trademark registered)
生产参考部署 (production reference, self-reported) : MedXpert
                    ← 非认证、非背书、非监管认可（not a certification or endorsement）

代码许可 (code license) : 本页不涉代码；LGD 治理线代码仓（如 uibc-core）为 Apache-2.0（see repo LICENSE）
                    本页与 LGD 理论表述文本不在任何代码许可覆盖范围内
引用格式 (cite as)      : 本页无独立 DOI —— 理论真源 zhaoxinghua09-cell/lgd-theory · concept DOI 10.5281/zenodo.22456647
```
