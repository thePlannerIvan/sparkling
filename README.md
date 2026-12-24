# <img src="assets/planners-desk.svg" width="32" height="32" alt="" /> Sparkling

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-2563eb)](LICENSE)

**不是一个只会说“您说得太对了”的笔记整理器，而是一个带着材料和你短兵相接的思考对手——专攻用反常撞击、横向挑衅与奥卡姆剃刀陪你打穿业务卡点。**

> [Planner’s Desk](https://demyth.info/skills/) · 作者：阿祖不看 TVC（小红书同名）· [demyth.info](https://demyth.info) · [Lawyif@163.com](mailto:Lawyif@163.com)

---

<p align="center">
  <a href="https://demyth.info/skills/#sparkling" title="点击观看 1080p 有声完整产品演示">
    <img src="https://demyth.info/skills/media/sparkling-preview-v1.webp" alt="Sparkling 产品交互演示：不是 AI 替你想，是 AI 逼你想" width="100%" />
  </a>
</p>

<p align="center">
  <em>不是 AI 替你想，是 AI 逼你想：高认知摩擦力研讨，撞出真正的 Aha! Moment · <a href="https://demyth.info/skills/#sparkling">观看 1080p 有声完整演示 ↗</a></em>
</p>

## 一句话看懂：它帮你做什么

你把一份复杂业务难题和背景材料扔给普通聊天窗口，AI 通常会直接给你吐出一篇 1500 字四平八稳的《深度原因分析综述》——读起来每一条都对，合上屏幕一条都没用。

**Sparkling** 制定了一套“高认知摩擦力共创协议”，让 AI 像高手一样陪你一轮轮碰撞：

```text
你的业务目标 + 零散材料（或带着已有研讨白板续接）
  → 1. 先定目标与方向：对齐要做成什么事与切入口，不写长篇综述，先点出材料里最扎眼的矛盾
  → 2. ~250 字短兵交锋：接住你的直觉，用反常识追问或跨角度联想刺一刀，每轮只留一个关键抉择给你
  → 3. 背后维护思维演化树：已否决的旧思路不再倒退重启，上游改道时下游自动标出重看，缺事实时提示补证
  → 4. 主要分支落定后输出两类精炼交付之一：
       ├─ 出口 A：一页纸《Aha! Moment 顿悟纪要》（核心判断 + 事实咬合 + 下一步动作）
       └─ 出口 B：《关键分歧与取证清单》（当前领先判断 + 待取证清单）
```

---

## 什么时候选我 vs 选别的 Skill

| 你的当下需求 | 用哪个 Skill | 分工 |
| --- | --- | --- |
| 卡在某个业务反常（如“满意度涨了但续费跌了”），手头有点材料想撞破思维惯性 | **本 Skill (`sparkling`)** | 高摩擦、快节奏、共创底层因果解释 |
| 手头是几百条访谈原话/社媒评论，需要全量分门别类并审计正反比例 | [`planners-quali-box`](https://github.com/thePlannerIvan/planners-quali-box) | `quali-box` 负责全量语料编码与可回源研究报告，不适合当轻快头脑风暴 |
| 已经讨论清楚核心判断，要把多家观点整理成整套商业提案主线并在 Planners-note 审阅打磨 | [`planners-proposal`](https://github.com/thePlannerIvan/planners-proposal) | `Proposal` 内部讨论阶段会按需调用 `sparkling`，但更重提案主线组织与审阅交接 |

---

## 30 秒上手与安装

### 方式一：通用 Agent 平台（Claude Code / Codex / Antigravity / Cursor，零插件即用）

**安装提示词（直接发给你的 Agent）**：

```text
请帮我安装 sparkling Skill：使用 npx skills add 安装 https://github.com/thePlannerIvan/sparkling。
```

或自己手动在终端运行（纯工作流协议 Skill，**不依赖任何脚本或第三方包**，装上即用）：

```bash
npx skills add https://github.com/thePlannerIvan/sparkling --skill sparkling -y
```

### 方式二：DSH（DeepSeek Harness 桌面端）用户

如果你使用 DeepSeek Harness（DSH），可以通过一键安装器 [Planners Form](https://github.com/thePlannerIvan/planners-form) 在设置页勾选安装 `sparkling`（或安装 `planners-proposal` 时一并装好）；本 Skill 为纯对话研讨协议，不依赖任何侧栏插件，在各平台使用体验完全一致。

### 装完怎么对 AI 开口？（直接复制）

```text
用 $sparkling 带着这些资料和我讨论：为什么近三个月用户满意度上升，但次月续费率在掉？
先别给我写总结报告，直接用反常和张力和我一轮轮碰撞推导。
```

---

<details>
<summary>开发者说明：思维树状态、出口格式与目录结构（普通用户可忽略）</summary>

### 核心机制

- **认知状态追踪（`sparkling-whiteboard.md`）**：维护 `正在聊 / 已定 / 已否 / 待重看 / 待聊` 五态思维演化树，支持跨会话断点续接；否决的旧假设不再重启，上游节点变向时下游自动标记重看。
- **两类收口出口**：《Aha! Moment 顿悟纪要》与《关键分歧与取证清单》；当卡点来自外部信息缺口时提示配合通用 `/research` 收集原始证据。

### 目录结构

```text
sparkling/
└── SKILL.md                   # 对话纪律、先定目标与方向、250 字单点交锋、思维树及两类结案格式
```

*(纯认知对话协议 Skill，无本地运行脚本与外部测试依赖。)*

</details>

---

## 品牌边界、开源协议与商业合作

- **许可协议**：以 [AGPL-3.0-only](LICENSE) 发布，允许商业使用；若对外提供修改版或网络服务，须按协议公开对应源码。
- **署名边界**：出处保留于 [NOTICE](NOTICE)，工作白板可留项目标识，最终客户汇报文件默认不带署名；商标边界见 [TRADEMARK.md](TRADEMARK.md)。
- **商业支持**：企业团队共创引导流程定制、战略工作坊支持或闭源授权，请联系 `Lawyif@163.com` 或访问 [demyth.info](https://demyth.info)，详见 [COMMERCIAL.md](COMMERCIAL.md)。

## 相关项目

- [Planners Proposal](https://github.com/thePlannerIvan/planners-proposal) —— 商业提案主线（Storyline）共创与审阅协议
- [Planners Quali Box](https://github.com/thePlannerIvan/planners-quali-box) —— 海量访谈与评论语料的定性洞察研究
- [Storytelling](https://github.com/thePlannerIvan/storytelling) —— 叙事推进与结构张力重构

## English Summary

Sparkling is a high-friction collaborative thinking Skill that turns AI from a polite summarizer into a sharp sparring partner. Using anomaly-driven probing, lateral provocation, Occam's razor pruning, and a live thought-tree whiteboard (`sparkling-whiteboard.md`), it helps strategists break through messy business problems round by round.
