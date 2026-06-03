# Law Practice Skills for Claude Code

Claude Code 法律实务技能集合。目前包含：

## Skills

### legal-issue-research — 法律问题检索

系统性法律议题研究：从法条梳理、问题识别、原因剖析，到政策追踪、案例对标，最终自动生成一份格式规范的 Word 检索报告。

**触发场景：**

| 场景 | 示例 |
|---|---|
| 研究某个法律议题 | "帮我研究高校科技成果转化的法律问题" |
| 政策落地障碍分析 | "数据出境新规在实务中有什么落地问题" |
| 法律框架全景梳理 | "竞业限制协议当前的法律框架是怎样的" |
| 案例做法对比 | "对比 A 和 B 在职务发明归属问题上的司法实践" |
| 法规变迁与影响 | "个保法相关配套规定最近有什么变化" |

## 安装

### 方式一：npx skills（推荐）

```bash
npx skills add yueyaozhang411-en/law-practice-skills@legal-issue-research -g -y
```

### 方式二：手动复制

```bash
mkdir -p ~/.claude/skills/legal-issue-research
cp legal-issue-research/SKILL.md ~/.claude/skills/legal-issue-research/
```

安装后重启 Claude Code，对话中输入 `/legal-issue-research 你想研究的问题` 即可触发。

## 环境要求

```bash
pip install python-docx
```

macOS 默认自带华文仿宋（STFangsong）字体，Windows/Linux 需自行安装或修改 SKILL.md 中的字体设置。

## 仓库结构

```
law-practice-skills/
├── README.md
├── LICENSE
├── legal-issue-research/   ← 法律问题检索
│   └── SKILL.md
└── (更多 skill 陆续添加...)
```

## License

MIT
