# Brandkit · 小型品牌策略及内容平台插件

> 接到一个业务需求，先装配，再动手。一页策略骨架锁住事实与语气，再把需求路由到四条内容能力线，直出可执行交付。

**给谁用**：品牌方市场部、5–20 人创意/地产/文旅工作室、独立顾问。
**解决什么**：装了一堆工具、接了一堆连接器，来了一个需求却不知道该调谁、按什么顺序、冲突了听谁的；以及四处事实口径不一导致四份物料一起返工。

---

## 30 秒上手

1. 不懂 agent：双击 `workbench.html` → 填 Brief → 生成策略一页纸、装配决策表、30 天内容日历、待确认项清单 → 复制或导出 Markdown。
2. 用 coding agent：把本目录作为 skill 安装（见下），直接说需求，例如「用 brandkit 处理这个 brief：……」。
3. 只想要方法论：读 `SKILL.md` + `references/strategy-core.md` + `references/guardrails.md`。

## 安装（Agent Skills 标准）

```bash
npx skills add hotstonex72/brandkit
```
或把整个 `brandkit/` 目录复制到你的 skills 目录（`.claude/skills/`、`.agents/skills/` 等，取决于 harness）。`SKILL.md` 的 frontmatter 提供 `name` / `description`，符合开放 Agent Skills 格式，跨 26+ harness 可用。

**零运行时依赖**：规则层是纯 Markdown；`catalog.json` 是可插拔契约，`adapters` 默认留空，换成你自己的工具集即可运行。`catalog.workbuddy.json` 是一份填好的示例配置，可整份替换或删除。

## 核心设计

| 层 | 文件 | 作用 |
|---|---|---|
| 规则层 | `SKILL.md` | 五步装配、MVS 策略骨架、四线路由、验收清单 |
| 方法论 | `references/strategy-core.md` | 定位句、三类证据、一条红线、母题与语气表 |
| 路由 | `references/four-lines-router.md` | 四线输入契约、降级路径、组合范式、装配留痕格式 |
| 护栏 | `references/guardrails.md` | 绝对禁止自拟清单、行业专属护栏、待确认项写法 |
| 契约 | `catalog.json` | 三槽判据、四线适配器槽位、裁决序、红黄绿信号 |
| 模板 | `templates/` | Brief、策略一页纸、30 天内容日历 |
| 评测 | `evals/cases.yaml` | 12 个装配决策与护栏用例，可复现跑分 |
| 界面 | `workbench.html` | 纯前端本地计算，不上传任何数据 |

## 三条不可让渡的原则

1. **不拟事实**：价格、面积、资质、定义、数据无出处即不写，只进「待确认项」并给出「补齐前处置」。
2. **不造品牌名**：客户未定名时用「本项目」占位。
3. **先装配后动手**：任何内容产出前完成三槽装配与裁决，不得凭直觉选工具。

护栏缺口**没有降级路径**——工具可以换，事实不能补。

## 边界

- 不产出市场调研原始数据、不代做媒介投放、不生成法律意见。
- 不替代客户确认事实；「待确认」是正式输出，不是失败。
- 不含任何客户品牌档案、VI、价格或私有资料；示例配置只列工具名。

## 许可

MIT。规则层与评测集可自由 fork 改造；若你补了新适配器，欢迎回一份 `catalog.<profile>.json`。
