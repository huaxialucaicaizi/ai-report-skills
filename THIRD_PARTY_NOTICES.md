# 第三方 skill 说明

`skills/` 下的 cn-year-end-review、cn-shuzhi-deck、cn-next-year-plan、brag-doc 这 4 个 skill 来自 [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills)（MIT 许可，版权归 Mohit Aggarwal，许可全文见每个 skill 文件夹里的 `LICENSE`）：

| skill | 原路径 |
| --- | --- |
| cn-year-end-review | plugins/pm-china-yearend/skills/cn-year-end-review |
| cn-shuzhi-deck | plugins/pm-china-yearend/skills/cn-shuzhi-deck |
| cn-next-year-plan | plugins/pm-china-yearend/skills/cn-next-year-plan |
| brag-doc | plugins/pm-career/skills/brag-doc |

**本仓库做过的修改**：只改了每个 SKILL.md 的开头信息——`description` 改短到 200 字以内（网页版 Claude 上传 skill 的长度要求），前三个改成中文；原来的 `version` 挪进 `metadata`，并加上 `license: MIT` 和原仓库地址。正文没有改动。
正文里提到的 `cn-jargon-translator`、`cn-level-mapper`、`self-review`、`promotion-packet`、`year-in-review` 等没有收录，需要的话去原仓库装。
