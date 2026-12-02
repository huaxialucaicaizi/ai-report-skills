# 年终汇报 Skill 合集（ai-report-skills）

**把一年的工作，做成一份讲得清、有亮点、抗得住追问的年终汇报。**

这是一套中文 Agent Skill（技能包），共 11 个，覆盖年终汇报从准备到上会的每一步：检查数据、写成果、提炼经验、讲差距、定明年目标、包装话术、做 PPT 和讲稿、模拟老板追问。

**通用格式，各个 AI agent 都能用。** 每个 skill 都是一个带 `SKILL.md` 的文件夹，遵循 [Agent Skills 开放标准](https://agentskills.io)。Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot、OpenCode、OpenClaw、Kimi Code CLI、Qwen Code、Trae、Qoder、Windsurf 等支持 Skill 的工具都能直接装；不支持 Skill 的聊天 AI，也可以把它转成一段提示词贴进去用（见[安装](#安装)）。

![改前：数据堆满一页；改后：一句话结论加一张图](examples/改后_一句话加一张图.png)

---

## 目录
1. [适合谁、能得到什么](#适合谁能得到什么)
2. [30 秒上手](#30-秒上手)
3. [方法论：年终汇报怎么讲](#方法论年终汇报怎么讲)
4. [11 个 skill 详解](#11-个-skill-详解)
5. [按需求挑 skill](#按需求挑-skill)
6. [安装](#安装)
7. [一次完整的使用流程](#一次完整的使用流程)
8. [常见问题](#常见问题)
9. [仓库结构](#仓库结构)
10. [第三方 skill 与致谢](#第三方-skill-与致谢)

---

## 适合谁、能得到什么

**适合**
- 年底要写年终总结、做述职 PPT、参加绩效评审的职场人
- 觉得「干了一年杂活，讲不出亮点」的人
- 手里有业绩表、项目记录、周报，但不知道怎么组织成一份汇报的人

**全部跑完，你会拿到 5 样东西**

| 交付物 | 内容 |
| --- | --- |
| 数据体检报告 | 表格里漏掉的月份、重复的行、写错的单位，以及每个问题怎么处理 |
| 年终总结正文 | 按 6 段结构写好，每个数字都标了出处 |
| 一页经验方法卡 | 把今年做成的一件事，整理成团队能照着做的步骤 |
| 述职 PPT 大纲和讲稿 | 每页标题、要讲的一句话、配什么图、讲几秒 |
| 追问清单 | 老板最可能问的问题，以及答题要点 |

---

## 30 秒上手

1. 在终端运行下面这行，按提示选你用的 agent（需要先装好 [Node.js](https://nodejs.org)）：
   ```bash
   npx skills add huaxialucaicaizi/ai-report-skills
   ```
2. 打开你的 agent，把业绩表、OKR 或工作记录给它
3. 说一句：

> 这是我今年的业绩表和年初的 OKR，下周给部门负责人述职，讲 10 分钟、问答 5 分钟，帮我从头做一遍。

agent 会先问你几个问题（听众是谁、他最关心什么），然后一步步做完。不用终端的话，看[安装](#安装)里的其他方式。

---

## 方法论：年终汇报怎么讲

这套方法拆了 4 条小红书年终汇报爆款（合计 10 万+ 收藏），合并去重后整理而来。一句话：

> **汇报前把素材和数据准备干净 → 正式汇报按 6 段讲 → 上会前被追问一遍；每一段都用「价值包装」，把「做了什么」讲成「创造了什么价值」。**

### 6 段结构

汇报只有一条主线：**今年交出了什么 → 还差什么 → 明年怎么做**。

| 段 | 讲什么 | 用什么模型 | 时长参考（15 分钟述职） |
| --- | --- | --- | --- |
| ① 开场 | 今年的背景、遇到的挑战、我的答案 | SCQA：背景 → 冲突 → 问题 → 答案 | 2 分钟 |
| ② 成果盘点 | 用 3 个数字概括 3 个重点项目，每个讲完整 | STAR：背景 → 任务 → 行动 → 结果 | 5 分钟 |
| ③ 经验萃取 | 把做成的事变成团队能复用的方法 | 拆关键动作 → 找因果 → 定流程 → 起名字 | 2 分钟 |
| ④ 差距分析 | 没做好的地方，怎么讲才不扣分 | GAPS：目标 → 分析 → 问题 → 方案 | 2 分钟 |
| ⑤ 明年规划 | 目标、策略、计划，对齐上级的目标 | OKR，或 3T：目标 → 工具 → 时间线 | 3 分钟 |
| ⑥ 收尾 | 感谢 + 要资源 | 「为了达成 X，需要 Y」 | 1 分钟 |

5 分钟的汇报就按比例压缩，②成果盘点永远是重点。

### 成果分三种情况讲

| 情况 | 怎么讲 |
| --- | --- |
| 目标达成了 | 对着年初的目标和 KPI 讲，不要只报做了多少事 |
| 目标没达成 | 现状 → 原因 → 已经采取的措施 → 展望，重点放在「我已经在做什么」 |
| 没有能量化的目标 | 讲前后对比，往「更多、更快、更好、更省」四个方向找数字 |

### 价值包装三招（贯穿全程）

| 招 | 做法 | 例子 |
| --- | --- | --- |
| 细节拔高 | 每件事往上推三层：做了什么 → 解决了什么问题 → 对公司目标贡献了什么 | 「整理客户反馈」→「把反馈归成 3 类交给产品，N 个问题已修复，对应今年『提升复购』的目标」 |
| 流程闭环 | 每件事讲完整：做了 A → 解决了 B → 达成了 C；没出事故也是结果 | 「维护老系统」→「今年零重大事故（去年同期 N 次），维护手册让新人上手快了 X 周」 |
| 卡点升华 | 不说「我不行」，说「遇到什么挑战 → 我怎么解决 → 学到什么」 | 「项目延期了」→「中途少了 2 个人，我砍掉三分之一需求先保核心功能，最后只延期 1 周」 |

**底线：只改说法，不改事实。** 数字和结果都来自你自己的材料，没有的就标【待你补充】，不估、不编、不抢团队的功劳。

---

## 11 个 skill 详解

`skills/` 下共 11 个：7 个为本仓库原创，4 个收录自第三方（MIT 许可，见[致谢](#第三方-skill-与致谢)）。

### 总控

#### `report-flow` 汇报总控 · 原创
- **做什么**：整套流程的入口。先问清 5 件事（听众、他关心什么、形式和时长、年初目标、你最想讲的一件事），再按方法论依次使用下面的 skill
- **你给它**：业绩表 / OKR / 工作记录，任意组合都行
- **它给你**：上面那 5 样交付物
- **怎么叫它**：「帮我做年终汇报」「帮我准备述职」
- 某个 skill 没装也能跑，总控里写了每一步「最少要做到什么」

### 汇报前

#### `data-checkup` 数据体检 · 原创
- **做什么**：自带一个 Python 检查脚本，查重复行、漏掉的月份、空值、存成文本的数字、单位突变（比如某个月写成了「元」）、大起大落的月份
- **你给它**：.csv 或 .xlsx 表格
- **它给你**：按严重程度排好的问题清单，每条附处理建议；**只报问题不改数据**，你确认后才另存一份清洗版
- **怎么叫它**：「帮我检查一下这个表」
- 需要 agent 能运行 Python（缺依赖时运行 `pip install pandas openpyxl`）；不能运行代码的 AI 会按 SKILL.md 里的清单手动检查

### 6 段结构

#### `story-builder` 讲成故事 · 原创 · 用于 ① 开场
- **做什么**：按「一句话结论 → 基线 → 转折 → 洞察 → 明年怎么做」排页；每页标题写成观点；把百分比翻译成老板听得懂的话（「环比 +23%」→「每月多卖 20 万」）
- **它给你**：逐页大纲（标题、要讲的一句话、配什么图、数字出处、讲稿）和「标题串读」

#### `find-conclusions` 找结论 · 原创 · 用于 ② 成果盘点
- **做什么**：从总量、趋势、结构、效率、异常 5 个方向找 3–5 条结论；数字用代码算；好消息坏消息都找
- **它给你**：结论清单（每条：一句话、数字、对比基线、计算出处、确定程度）和计算底稿

#### `cn-year-end-review` 年终总结 · 第三方 · 用于 ②④⑥
- **做什么**：写中文年终总结 / 述职报告：年度概述、目标完成情况、重点项目（STAR）、能力成长、不足与反思、明年规划、需要的支持
- **它给你**：完整正文、一页摘要、数据来源表、可能被问的问题

#### `experience-extract` 经验萃取 · 原创 · 用于 ③
- **做什么**：4 步：拆关键动作（去掉它结果会不会变差）→ 找因果（标明依据）→ 定流程（输入、动作、输出、谁做、常见的坑）→ 起一个好记的名字
- **它给你**：一页方法卡、30 秒汇报话术、明年怎么推广
- **怎么叫它**：「帮我把这个项目萃取成一套方法」

#### `cn-next-year-plan` 明年规划 · 第三方 · 用于 ⑤
- **做什么**：定明年的个人 OKR 或 KPI，对齐上级目标；每个目标带基线和数据来源；做个人发展计划（70% 实践、20% 向人学、10% 课程）
- **它给你**：目标对齐表、OKR 草稿、发展计划、季度里程碑、和老板谈目标的话术

### 贯穿全程

#### `value-framing` 价值包装 · 原创
- **做什么**：用细节拔高、流程闭环、卡点升华三招改写你的工作描述；不编事实，缺的数字标【待你补充】；去掉「赋能、打通、闭环」这类空话
- **你给它**：工作清单、周报、写好的段落都行
- **它给你**：「原话 → 改写 → 用了哪招 → 需要你补的事实」对照表，以及一段 30 秒的年度亮点开场
- **怎么叫它**：「我今年干的都是杂活，帮我包装一下」

#### `brag-doc` 成就日志 · 第三方（英文，可用中文提问）
- **做什么**：平时记录每一项成果，每条先写影响、带数字和证据，年底写总结时直接取用
- **建议**：明年开始用，每月记一次，年底就不用从头回忆了

### 做 PPT 和上会

#### `cn-shuzhi-deck` 述职 PPT 和讲稿 · 第三方
- **做什么**：按你的时长做时间预算（每分钟约 200–250 字）；每页标题写结论不写主题；最重要的成果放在前 3 分钟
- **它给你**：逐页大纲、配图建议、逐页讲稿（带秒数）、3 分钟一页版、彩排和问答清单

#### `boss-grill` 模拟老板追问 · 原创
- **做什么**：扮演挑剔的老板（可选财务型、业务型、直属领导型），从口径、基线、因果、挑数据、风险、下一步 6 个角度追问；一次问一个，等你回答再点评
- **它给你**：练习模式（一问一答）或清单模式（问题 + 答题要点），最后附一份上会要备好的数字
- **怎么叫它**：「你扮演我老板，问我最狠的问题」

---

## 按需求挑 skill

| 你的情况 | 装这几个 |
| --- | --- |
| 想从头到尾做一遍 | 全部 11 个，从 `report-flow` 开始 |
| 只要写年终总结文档 | `cn-year-end-review` + `value-framing` |
| 只要做述职 PPT | `cn-shuzhi-deck` + `story-builder` |
| 干了一年杂活，讲不出亮点 | `value-framing` + `experience-extract` |
| 表格很乱，怕数字算错 | `data-checkup` + `find-conclusions` |
| 要定明年目标 / OKR | `cn-next-year-plan` |
| 怕上会被问住 | `boss-grill` |

只装其中几个：`npx skills add huaxialucaicaizi/ai-report-skills --skill value-framing --skill boss-grill`

---

## 安装

按你用的工具，选一种方式。

### 方式 1：一条命令，装到任意 agent（推荐）
用开源的 [skills 命令行工具](https://skills.sh)，它支持 50 多个 agent，会自动把文件放到对应的目录。需要先装好 [Node.js](https://nodejs.org)。

```bash
# 交互式：列出 11 个 skill 和你电脑上的 agent，勾选即可
npx skills add huaxialucaicaizi/ai-report-skills

# 装到所有 agent、全部 11 个，不再询问
npx skills add huaxialucaicaizi/ai-report-skills --all

# 只装给某几个 agent（名字见下表「-a 参数」一列），-g 表示装到用户目录、所有项目都能用
npx skills add huaxialucaicaizi/ai-report-skills -a codex -a cursor -g
```

### 方式 2：手动复制文件夹
把仓库下载下来，把 `skills/` 里的文件夹复制到你的 agent 的 skills 目录。「项目目录」只在当前项目生效，「全局目录」所有项目都能用。

```bash
git clone https://github.com/huaxialucaicaizi/ai-report-skills
cp -r ai-report-skills/skills/* <下表里的目录>
```

| Agent | -a 参数 | 项目目录 | 全局目录 |
| --- | --- | --- | --- |
| Claude Code | `claude-code` | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `codex` | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `cursor` | `.agents/skills/` | `~/.cursor/skills/` |
| Gemini CLI | `gemini-cli` | `.agents/skills/` | `~/.gemini/skills/` |
| GitHub Copilot | `github-copilot` | `.agents/skills/` | `~/.copilot/skills/` |
| OpenCode | `opencode` | `.agents/skills/` | `~/.config/opencode/skills/` |
| OpenClaw | `openclaw` | `skills/` | `~/.openclaw/skills/` |
| Kimi Code CLI | `kimi-code-cli` | `.agents/skills/` | `~/.agents/skills/` |
| Qwen Code | `qwen-code` | `.qwen/skills/` | `~/.qwen/skills/` |
| Trae / Trae CN | `trae` / `trae-cn` | `.trae/skills/` | `~/.trae/skills/` / `~/.trae-cn/skills/` |
| Qoder | `qoder` | `.qoder/skills/` | `~/.qoder/skills/` |
| Windsurf | `windsurf` | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
| Kiro CLI | `kiro-cli` | `.kiro/skills/` | `~/.kiro/skills/` |
| Antigravity | `antigravity` | `.agents/skills/` | `~/.gemini/config/skills/` |
| iFlow CLI | `iflow-cli` | `.iflow/skills/` | `~/.iflow/skills/` |

目录来自 skills 命令行工具的[支持列表](https://github.com/vercel-labs/skills)，各工具更新后可能变化，以它们自己的文档为准。`.agents/skills/` 是多家工具共用的通用目录。

### 方式 3：网页版 / 桌面 App 上传 ZIP
有的 AI 产品支持在网页或桌面 App 里上传 skill（比如 Claude 的「自定义 → 技能」）。到 [`dist/`](dist/) 下载对应的 ZIP，按该产品的说明上传即可。ZIP 里第一层就是 skill 文件夹本身，不要解压后重新压缩。

### 方式 4：不支持 Skill 的聊天 AI（豆包、DeepSeek、ChatGPT 等网页聊天）
把 skill 转成一段提示词，贴进对话框再提需求：

```bash
npx skills use huaxialucaicaizi/ai-report-skills --skill value-framing
```

不用命令行的话，直接打开 `skills/<skill 名>/SKILL.md`，把全文复制进对话框，开头加一句「请按下面的说明帮我做」。这种方式下 AI 不能运行检查脚本，`data-checkup` 会按清单手动检查。

---

## 一次完整的使用流程

以「下周给部门负责人做 10 分钟述职」为例：

| 步骤 | 你说 / 你做 | agent 用的 skill | 你拿到 |
| --- | --- | --- | --- |
| 1 | 给它业绩表和 OKR，说「帮我做年终汇报」 | `report-flow` | 5 个问题，答完进入下一步 |
| 2 | 确认体检发现的问题（比如「4 月是导出时漏了」） | `data-checkup` | 体检报告 + 清洗后的表 |
| 3 | 看一遍结论，补上【待你补充】的原因 | `find-conclusions` → `cn-year-end-review` | 年终总结正文 + 数据来源表 |
| 4 | 选一个最成功的项目 | `experience-extract` | 一页方法卡 |
| 5 | 贴上你觉得「很杂」的工作清单 | `value-framing` | 改写对照表 |
| 6 | 告诉它明年老板的目标 | `cn-next-year-plan` | 明年 OKR + 发展计划 |
| 7 | 说「做成 10 分钟的 PPT 和讲稿」 | `cn-shuzhi-deck` | 逐页大纲 + 讲稿 |
| 8 | 说「你扮演我老板问我」 | `boss-grill` | 追问练习 + 必备数字 |

完整示例见 [`examples/示意_完整跑通.md`](examples/示意_完整跑通.md)。示例里故意埋了漏月、重复行和单位写错：不体检，全年会被算成「完成目标 101%」；体检之后，真实数字是 98%。

---

## 常见问题

**支持哪些 AI？**
所有支持 Agent Skills 标准的工具都能直接装（见[安装](#安装)里的表）。不支持的聊天 AI，用方式 4 转成提示词也能用，只是不能自动运行检查脚本。

**公司数据能上传吗？**
先看公司规定，规定不能上传的就不要传。能传的也建议先脱敏：客户名、手机号、员工姓名换成代号。

**它会不会编数字？**
每个 skill 都写了「不编」的规矩：数字从你的原表算，原因和经历没有就标【待你补充】问你。但 AI 仍可能出错，放进 PPT 的关键数字请自己在原表里再对一遍。

**我不会写代码，能用吗？**
能。用方式 1 只需要复制一行命令；用方式 3、4 完全不碰命令行。之后都是用中文跟 AI 说话。

**为什么有的 skill 是英文的？**
`brag-doc` 原作者用英文写的，用中文提问，AI 也会用中文回答。

**和直接问 AI「帮我写年终总结」有什么区别？**
直接问，通常会得到一份格式完整、但哪里都对不上你实际情况的模板。这套 skill 会先问清听众、先查数据、每个数字标出处，并且按评审最看重的顺序组织内容。

---

## 仓库结构

```
ai-report-skills/
├── skills/                    # 11 个 skill，每个一个文件夹（SKILL.md + 附件）
│   ├── report-flow/           # 总控 · 原创
│   ├── data-checkup/          # 数据体检 · 原创（含 scripts/checkup.py）
│   ├── find-conclusions/      # 找结论 · 原创
│   ├── story-builder/         # 讲成故事 · 原创
│   ├── experience-extract/    # 经验萃取 · 原创
│   ├── value-framing/         # 价值包装 · 原创
│   ├── boss-grill/            # 模拟老板追问 · 原创
│   ├── cn-year-end-review/    # 年终总结 · 第三方（含 LICENSE）
│   ├── cn-shuzhi-deck/        # 述职 PPT 和讲稿 · 第三方（含 LICENSE）
│   ├── cn-next-year-plan/     # 明年规划 · 第三方（含 LICENSE）
│   └── brag-doc/              # 成就日志 · 第三方（含 LICENSE）
├── dist/                      # 11 个 ZIP，给支持上传的网页版 / App 用
├── examples/                  # 示意数据和完整跑通记录
├── tools/build_zips.py        # 重新打包 ZIP 的脚本
├── THIRD_PARTY_NOTICES.md     # 第三方来源和修改说明
└── LICENSE
```

---

## 第三方 skill 与致谢

- `cn-year-end-review`、`cn-shuzhi-deck`、`cn-next-year-plan`、`brag-doc` 来自 [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills)，MIT 许可，版权归原作者 Mohit Aggarwal，许可全文在每个文件夹的 `LICENSE` 里。本仓库只改了每个 SKILL.md 开头的简介（压到 200 字以内，部分网页版上传要求），正文未改动，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- 方法参考：金字塔原理（Barbara Minto）、SCQA、STAR、GAPS、OKR，以及小红书博主珍波椰去冰、彤儿学姐、爱女孩的面条、几口酱聊AI 分享的年终汇报思路
- 安装工具：[skills 命令行工具](https://github.com/vercel-labs/skills)（MIT）；格式标准：[Agent Skills](https://agentskills.io)

## 作者
华夏路菜菜子（AI 创业者）。欢迎在 Issue 里告诉我你用的是哪个 agent、汇报场景是什么，或者哪一步还不好用。

## 许可
原创部分为 MIT 许可；第三方 skill 沿用其原许可（MIT）。
