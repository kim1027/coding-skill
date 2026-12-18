# 安装 coding-standards 与 seo-geo-standards(写给 AI agent)

本仓库有两个 skill:`coding-standards`(编码规范，入口)和 `seo-geo-standards`(公开页的 SEO / GEO 清单，由前者在需要时引过去)。
用户让你「按这个文件安装 coding-standards」时，照下面三步把两个都装上。每一步做完，把结果(装到了哪、改了哪个文件)报给用户;
某一步做不了就说明原因并停下，不要猜路径。

## 1. 装 skill

在终端跑(有 bun 用 `bunx`,否则用 `npx`):

```bash
npx skills add kim1027/coding-skill -g -a <agent> -y
```

`<agent>` 写你自己;用户还用别的 agent 时可以一起写，空格隔开:

| agent       | `<agent>`     |
| ----------- | ------------- |
| Claude Code | `claude-code` |
| Codex       | `codex`       |
| Cursor      | `cursor`      |
| Antigravity | `antigravity` |
| Gemini CLI  | `gemini-cli`  |
| opencode    | `opencode`    |

不在表里的跑 `npx skills add kim1027/coding-skill -g`,在它列出的 agent 里选。

`-y` 会把两个 skill 一起装上。装完 `~/.agents/skills/coding-standards/SKILL.md` 与 `~/.agents/skills/seo-geo-standards/SKILL.md`
一定存在。Codex、Cursor、Gemini CLI、opencode 直接读 `~/.agents/skills`;Claude Code、Antigravity 会在各自的 skills 目录
(`~/.claude/skills`、`~/.gemini/config/skills`)里多出指向它们的软链。

没有 node 也没有 bun 时，手动装:

```bash
git clone https://github.com/kim1027/coding-skill.git ~/.local/share/coding-skill
mkdir -p ~/.agents/skills
for s in coding-standards seo-geo-standards; do
  ln -s ~/.local/share/coding-skill/skills/$s ~/.agents/skills/$s
  # Claude Code 再加这一条(Antigravity 同理，目录换成 ~/.gemini/config/skills,前缀 ../../../)
  ln -s ../../.agents/skills/$s ~/.claude/skills/$s
done
```

## 2. 在你的全局说明文件里加一段

skill 平时只有简介在上下文里，正文要 agent 自己判断「该用了」才读。所以要在每次会话都会加载的全局说明文件里写明
「写代码前先读它」。

| agent       | 全局说明文件                                                             |
| ----------- | ------------------------------------------------------------------------ |
| Claude Code | `~/.claude/CLAUDE.md`(设了 `CLAUDE_CONFIG_DIR` 时在那个目录下)          |
| Codex       | `~/.codex/AGENTS.md`(设了 `CODEX_HOME` 时在那个目录下)                  |
| Antigravity | `~/.gemini/config/GEMINI.md`                                             |
| Gemini CLI  | `~/.gemini/GEMINI.md`                                                    |
| opencode    | `~/.config/opencode/AGENTS.md`                                           |
| Cursor      | 没有全局文件:把下面那段给用户，请用户贴进 Cursor 设置的 Rules → User Rules |
| 其它        | 问用户全局说明文件在哪;没有就跳过这一步，告诉用户                        |

做法:

- 文件不存在就新建。
- 文件里已经有 `<!-- coding-skill:begin -->` 到 `<!-- coding-skill:end -->` 这一段，就整段换成下面的新内容，不要重复加。
- 没有就加在文件末尾。
- 文件里原有的编码规则如果和 skill 重复，列给用户看，**问过再删**,不要擅自删用户写的规则。

Claude Code 用这段(多一行 `@` 导入，启动时直接把整份规范导入进来):

```markdown
<!-- coding-skill:begin -->
## 编码规范

@~/.claude/skills/coding-standards/SKILL.md

上面导入的是 skill `coding-standards`(来源 github.com/kim1027/coding-skill),已在上下文里，不必再用 Skill 工具重读。
写或改代码、写实现方案、派 subagent、做 code review 之前逐条对照它，并把约束写进方案、subagent 说明与 reviewer 视角。
项目另有编码规范(项目 `AGENTS.md` / `CLAUDE.md` 指向的文件)的两份都读，冲突以项目为准。
规范只在那个仓库里改，不在本文件另写。
<!-- coding-skill:end -->
```

其它 agent 用这段:

```markdown
<!-- coding-skill:begin -->
## 编码规范

写或改代码、写实现方案、派 subagent、做 code review 之前，先读 skill `coding-standards`
(`~/.agents/skills/coding-standards/SKILL.md`,来源 github.com/kim1027/coding-skill),
并把其中的约束写进方案、subagent 说明与 reviewer 视角。
项目另有编码规范(项目 `AGENTS.md` / `CLAUDE.md` 指向的文件)的两份都读，冲突以项目为准。
规范只在那个仓库里改，不在本文件另写。
<!-- coding-skill:end -->
```

## 3. 验证

- `ls ~/.agents/skills/coding-standards/SKILL.md ~/.agents/skills/seo-geo-standards/SKILL.md` 两个都有输出。
- 第 2 步的文件里能 grep 到 `coding-skill:begin`,且只有一处。
- 告诉用户：新开一个会话后生效;以后更新跑 `npx skills update coding-standards seo-geo-standards -g`。
