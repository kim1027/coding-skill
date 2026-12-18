# coding-skill

写代码相关的通用规范，做成两个 skill,一次装好:

| skill | 管什么 |
| --- | --- |
| [`coding-standards`](skills/coding-standards/SKILL.md) | 卫语句、不写自由函数(逻辑进类)、复用优先、注释讲 why(TS 用 JSDoc)、`@/` 别名、前后端按业务模块划分目录、wire 字段与 drizzle schema 用 snake_case、高内聚低耦合的判据、编码前置纪律(产品变动先出产品与 UI 设计、等确认再写码)、改代码用编辑工具不用 sed、不做 TDD、一次性脚本用完即删 |
| [`seo-geo-standards`](skills/seo-geo-standards/SKILL.md) | 公开页的 SEO / GEO 前置清单：方案里先定的六项、写代码时的登记 / 301 / 内链、验收与发布后的台账和索引提交 |

`coding-standards` 是入口：写代码前总会读它，它在碰到公开页时再把 agent 带到 `seo-geo-standards`。
适用于支持 Agent Skills 的 agent:Claude Code、Codex、Cursor、Antigravity、Gemini CLI、opencode 等。

## 安装

### 方式一：命令行

```bash
npx skills add kim1027/coding-skill -g -a claude-code codex
# 或
bunx skills add kim1027/coding-skill -g -a claude-code codex
```

- `-g` 装到用户级，所有项目都能用;`-a` 后面写你用的 agent,空格隔开(`claude-code` / `codex` / `cursor` / `antigravity` /
  `gemini-cli` / `opencode` …),不写会让你选。
- 不加 `-s` 时两个 skill 一起装;只要其中一个就加 `-s coding-standards`。
- 规范装在 `~/.agents/skills/<skill 名>`。Codex、Cursor、Gemini CLI、opencode 直接读这里;
  Claude Code、Antigravity 会在各自的 skills 目录里建一个指过来的软链。
- 装完再照 [INSTALL.md](INSTALL.md) 第 2 步，在 agent 的全局说明文件里加一段(原因见下文)。

### 方式二：让 agent 帮你装

在任意 agent 的输入框里贴一句:

> 按 https://raw.githubusercontent.com/kim1027/coding-skill/main/INSTALL.md 帮我安装 coding-standards skill。

agent 会装好两个 skill,并在它自己的全局说明文件里加上指向 `coding-standards` 的一段。

## 为什么还要在全局说明文件里加一段

skill 平时只有一句简介在 agent 的上下文里，正文要 agent 自己判断「该用了」才会读。全局说明文件
(`~/.claude/CLAUDE.md`、`~/.codex/AGENTS.md`、Antigravity 的 `~/.gemini/config/GEMINI.md` 等)每次会话都会加载，
在里面写明「写代码前先读 coding-standards」,规范才不会被跳过。Claude Code 支持 `@` 导入，那一段会直接把整份规范导入进来。

## 更新

```bash
npx skills update coding-standards seo-geo-standards -g
```

## 修改规范

- 只改 `skills/*/SKILL.md`,提交推送后各机器跑一次更新。不要在 `CLAUDE.md` / `AGENTS.md` / `GEMINI.md` 里另写一份。
- 只属于某个项目的约定(lint 门禁管到哪、配置项为什么这么设、目录路径、SEO 选词存档放哪、品牌后缀、现有公开页表)
  写在项目自己的文档里(如 `docs/standards/coding.md`、`docs/standards/seo-geo.md`),由项目的 `AGENTS.md` 指过去;
  skill 会让 agent 两份都读，冲突以项目为准。
- 想边改边生效：把 `~/.agents/skills/<skill 名>` 换成指向本仓库 `skills/<skill 名>` 的软链(这样装的不归 `skills update` 管，
  改完直接生效，推送照常)。
