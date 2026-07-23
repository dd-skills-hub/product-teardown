# product-teardown — 产品拆解与切入点挖掘 Skill

给 Claude Code 的商业级产品分析 skill：输入一个目标产品（URL/名字/流量截图），产出一份**带证据佐证的 23 节拆解报告**——从「它为什么赢」到「你从哪里切」：问题分层、用户付费分层、差评转机会、增长事件链、收入区间估算、最细 ICP、PRD、假门验证方案、前 100 客户获取、增长循环、30 天执行计划。

方法论逆向自一篇百万月访客产品（flowmusic.app）的深度拆解，核心纪律：**证据先行，结论向钱**——每个论断可溯源，拿不到的数据明说不编造，每个洞见落到读者可执行的动作。

## 目录结构

```
product-teardown/
├── SKILL.md            # 工作流入口：4 步流程 + 洞见八件套 + Quality Bar + 常见错误
├── research-sop.md     # Phase 1 证据收集：7 维度采集清单 + 工具路由
├── report-template.md  # Phase 2/3 输出：23 节报告模板（逐节必备要素）
└── README.md           # 本文件（安装与发布指南，Claude 不需要读它）
```

## 安装

### 方式 A：skills CLI 一键安装（推荐）

```bash
npx skills add dd-skills-hub/product-teardown -g -y
```

### 方式 B：手动安装

```bash
git clone https://github.com/dd-skills-hub/product-teardown.git ~/.claude/skills/product-teardown
```

（或直接把文件夹拷到 `~/.claude/skills/product-teardown/`）

### 方式 C：项目/团队安装

放到项目仓库的 `.claude/skills/product-teardown/` 并 commit（注意确认项目 `.gitignore` 没有忽略 `.claude/`）。团队成员拉取仓库后自动获得。

装好后新开 Claude Code 会话，说一句「拆解一下 xxx 产品」应能看到它自动触发。

## 依赖说明

**skill 本体零依赖**：证据收集全部使用 Claude Code 内置的 WebSearch + WebFetch，复制文件夹即完整可用，无需安装任何 CLI 或配置任何 API key。

两个可选增强 skill（装了会被自动利用，没装自动跳过、不影响运行）：

```bash
# 流量/关键词/外链估算（免 API）
npx skills find competitor-seo-analysis   # 找到后 npx skills add 对应包 -g -y

# 近 30 天社交舆论聚合（部分数据源需按其文档配置 API key）
npx skills find last30days
```

## 安装自检

装好后新开一个 Claude Code 会话，跑：

```
拆解一下 <任意产品名，如 Notion>，我是独立开发者，想找切入点
```

合格标准（skill 内置 Quality Bar 的外部验收版）：

- [ ] Claude 声明使用了 product-teardown skill，并先执行证据收集（联网搜索/读页），而不是直接凭记忆写
- [ ] 报告为 23 节结构，开场有结论速览表
- [ ] 事实性数字/引语带来源；拿不到的数据在缺口清单中明说
- [ ] 有收入区间估算表、增长事件链、收窄成一段话的最细 ICP、带数字及格线的验证方案、30 天按天计划
- [ ] 差评/舆论有可点开核实的出处（Reddit/HN/App Store 页面等）

## 使用建议

- 给 Claude 附上 Traffic.cv / Similarweb 流量截图效果最好——skill 会把用户提供的数据当第一手证据优先采信
- 说「快速版/简版」可裁剪篇幅，但洞见八件套（问题分层/用户分层/差异一句话/差评转机会/增长公式/收入估算/护城河/结构性洞察）不会被裁
- 默认读者画像是独立开发者/1-3 人小团队；如果你是其他角色（VC/大厂 PM），在请求里说明，切入点建议会随之调整

## 维护者说明

- 发布仓库：https://github.com/dd-skills-hub/product-teardown （SKILL.md 在仓库根目录）
- skills.sh 页面：https://skills.sh/dd-skills-hub/product-teardown
- 更新流程：改文件 → push；使用者跑 `npx skills update` 获取新版
- 改动前检查：SKILL.md frontmatter 的 `name` 只含小写字母/数字/连字符；`description` 只写触发条件（不概括工作流）；.md 之间互相引用保持相对路径

## 版本记录

- v1.2 — 采集主力改回内置 WebSearch/WebFetch（零依赖，即拷即用）；保留 App Store 先搜 URL 再读页、`site:` 定向搜索、失败重试等实测经验
- v1.1 — 曾集成 agent-reach 采集路由（已回退，改为纯内置工具方案）
- v1.0 — 首版：23 节模板 + 7 维度证据 SOP + 洞见八件套，经 TDD 基线/合规双测试验证
