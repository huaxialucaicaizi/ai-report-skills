# 年终汇报 Skill 合集（ai-report-skills）

把一年的工作，做成一份讲得清、有亮点、抗得住追问的年终汇报。一套方法，每一步配一个 Claude Skill，全中文。

这套方法是拆了 4 条小红书年终汇报爆款（合计 10 万+ 收藏）之后整理出来的：汇报前把素材和数据准备干净，正式汇报按 6 段讲，上会前被追问一遍；每一段都用「价值包装」把「做了什么」说成「创造了什么价值」。

![改前改后](examples/改后_一句话加一张图.png)

## 方法 × skill 对照
| 步骤 | 讲什么 | skill | 来源 |
| --- | --- | --- | --- |
| 总控 | 先问清听众，按顺序调用下面所有 skill | `report-flow` | 本仓库 |
| 汇报前 | 数据体检：漏月、重复、单位错 | `data-checkup` | 本仓库（自带检查脚本） |
| ① 开场 | 一句话结论 + 背景、挑战、答案 | `story-builder` | 本仓库 |
| ② 成果盘点 | 3 个数字讲 3 个项目，结论带出处 | `find-conclusions` · `cn-year-end-review` | 本仓库 · 第三方 |
| ③ 经验萃取 | 把做成的事变成团队能复用的方法 | `experience-extract` | 本仓库 |
| ④ 差距分析 | 没做好的怎么讲 | `cn-year-end-review` | 第三方 |
| ⑤ 明年规划 | 个人 OKR、发展计划、和老板谈目标 | `cn-next-year-plan` | 第三方 |
| ⑥ 收尾 | 感谢 + 要资源 | `cn-year-end-review` | 第三方 |
| 贯穿全程 | 价值包装三招：细节拔高、流程闭环、卡点升华 | `value-framing` | 本仓库 |
| 平时 | 成就日志，年底直接取素材 | `brag-doc` | 第三方 |
| 做 PPT | 时间预算、标题即结论、逐页讲稿 | `cn-shuzhi-deck` | 第三方 |
| 上会前 | 扮演挑剔的老板一页页追问 | `boss-grill` | 本仓库 |

另外推荐装上 Claude **官方 Data 插件**（在 Claude 的插件目录里一键添加），用它的 explore-data 和 validate-data 做数据体检和自查。

## 三条规矩
- **数字可追溯**：每个数字都能指回原表的哪几行、哪一列、什么公式，用代码算，不心算
- **不编**：数据里没有的原因和经历，标成【待你补充】问你
- **只改说法不改事实**：包装是换讲法，不是夸大，分清「我」和「团队」

## 安装
**网页版 / 桌面版 Claude**
1. 到 `dist/` 下载 ZIP，一个 skill 一个，建议全装
2. Claude →「自定义 → 技能」（Customize > Skills）→「+」→「创建技能 → 上传技能」→ 选 ZIP
3. 打开开关。之后说「帮我做年终汇报」就会从 `report-flow` 开始

需要开启「代码执行和文件创建」，体检脚本和计算都要跑代码。

**Claude Code**
```bash
git clone https://github.com/huaxialucaicaizi/ai-report-skills
cp -r ai-report-skills/skills/* ai-report-skills/third_party/pm-claude-skills/*/ ~/.claude/skills/
```

## 怎么用
> 这是我今年的业绩表和年初的 OKR，下周给部门负责人述职，10 分钟讲 5 分钟问，帮我从头做一遍。

也可以只用其中一步：
> 帮我体检一下这个表 ／ 我今年干的都是杂活，帮我包装一下 ／ 把这个项目萃取成一套方法 ／ 帮我定明年 OKR ／ 你扮演我老板，问我最狠的问题

## 看一个完整例子
`examples/` 里有一份故意埋了坑的示意数据（漏月、重复行、单位写错），以及从体检到追问的完整记录：[示意_完整跑通.md](examples/示意_完整跑通.md)。不体检，全年会被算成「完成目标 101%」；体检之后，真实数字是 98%。

## 第三方 skill 与致谢
- `third_party/pm-claude-skills/` 下的 4 个 skill（cn-year-end-review、cn-shuzhi-deck、cn-next-year-plan、brag-doc）来自 [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills)，MIT 许可，版权归原作者；本仓库只改短了 description，详见 [NOTICE](third_party/pm-claude-skills/NOTICE.md)
- 方法参考：金字塔原理（Barbara Minto）、SCQA、STAR、OKR，以及小红书博主珍波椰去冰、彤儿学姐、爱女孩的面条、几口酱聊AI 分享的年终汇报思路
- `skills/` 下的 7 个 skill 为本仓库原创

## 作者
华夏路菜菜子（AI 创业者）。欢迎提 Issue 告诉我你的汇报场景。

## 许可
本仓库原创部分为 MIT；第三方部分沿用其原许可。
