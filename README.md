# myskillsforclaude

个人 Claude Code / SKILL.md 技能仓库。

## 已收录的技能

| 技能 | 说明 |
|---|---|
| [`clone-ui`](skills/clone-ui) | 像素级还原任意网页 / 截图 / Figma frame，输出 React、Vue、Next.js、Astro、Svelte 或纯 HTML。7 阶段流程 + 5 轮校验（含对抗性子 agent 抓视觉漂移）+ 反幻觉溯源机制。来源：[santowilem/skills](https://github.com/santowilem/skills)（MIT）。 |

## 安装

用 [`skills`](https://skills.sh) CLI 从本仓库安装单个技能（全局可用）：

```bash
npx skills add 826955639-maker/myskillsforclaude --skill clone-ui
```

或者手动软链接到 Claude Code 的技能目录：

```bash
git clone https://github.com/826955639-maker/myskillsforclaude
ln -s "$(pwd)/myskillsforclaude/skills/clone-ui" ~/.claude/skills/clone-ui
```

装好后重启 Claude Code，技能即在任何会话中自动可用。
