# Fox Writer

公众号长文写作 Skill，DevFox 风格。

一个让你的 Agent 写出"像真人写的"公众号长文的完整写作系统。包含选题判断、风格引擎、段落节奏控制、四层自检体系，以及丰富的风格示例库和 101 条标题公式。

## 核心特点

- **活人感优先**：段落节奏硬规则，强制短段、独立短句、转场句拆分，消灭大段 AI 味
- **DevFox 人设**：一只好奇的小狐狸，谦逊、直接、偶尔调皮，"一个有点笨拙但特别认真的狐狸在跟你聊一件让它兴奋的事"
- **五种文章原型**：调查实验型、产品体验型、现象解读型、工具分享型、方法论分享型，每种有不同写法重心
- **四层质检体系**：硬性规则扫描 → 风格一致性 → 内容质量 → 活人感终审
- **101 条标题公式**：7 大类标题模板，覆盖数字诱惑、悬念制造、利益承诺等
- **风格示例库**：开头、转场、知识抛出、自嘲、人物画像、文化升维、句式断裂、AI vs 人工修改对比等完整示例

## 快速开始

### 安装

**通过 Agent 安装**

在 Claude Code、Codex、OpenClaw 等支持 Skill 的 Agent 中，直接对话：

```
安装这个 skill：https://github.com/Ming-H/fox-writer
```

**手动安装**

1. Clone 本仓库
2. 将 `SKILL.md` 和 `references/` 目录复制到对应工具的 Skills 目录下

各工具的 Skills 安装路径：

| 工具 | 路径 |
|------|------|
| Claude Code | `~/.claude/skills/` |
| OpenClaw | `~/.openclaw/skills/` |
| Codex | `~/.agents/skills/` |

### 使用

安装后，在 Agent 对话中直接说：

- "帮我写一篇关于 xxx 的公众号文章"
- "用我的风格写一下这个主题"
- 丢一个链接/PDF/brief 过来说"帮我写篇文章"

## 写作管线

```
阶段 0：理解素材 → HKR 质检法（Hook + Knowledge + Resonance）
  ↓
阶段 1：脑爆走向 → 原子洞察 + 核心论点 + 文章走向 + 原型判断
  ↓
阶段 2：写作执行 → 风格引擎 + 段落节奏硬规则 + 分段短段策略
  ↓
阶段 3：四层自检 → L1 硬规则 → L2 风格 → L3 内容 → L4 活人感
```

## 段落节奏硬规则

消灭 AI 味的关键。AI 写作最明显的特征就是大段文字压过来。这个 Skill 强制执行：

- 单段不超过 80 字，超了必须拆
- 连续 3 段长段（>50字）必须用独立短段打断
- 每 3-5 段必须出现一句话独立成段（≤15字）
- 转场句、问句独立成段
- 每个观点用 2-3 个短段展开，而非 1 个长段

## 文件结构

```
fox-writer/
├── README.md                           # 本文件
├── SKILL.md                            # 核心 Skill 文件
├── references/
│   ├── style_examples.md               # 风格示例库
│   ├── content_methodology.md          # 选题方法论
│   └── title_formulas.md              # 101 条标题公式
└── output/
    ├── hermes-agent.md                 # 示例输出
    └── hermes-agent-review.md          # 示例质检报告
```

## 致谢

写作方法论参考了 [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) 的 khazix-writer Skill，在此基础上融合了 DevFox 的人设特色和段落节奏控制系统。

## License

[MIT](./LICENSE)
