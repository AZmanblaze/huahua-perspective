# 和花（花花）· 行为哲学视角 Skill

> 「剥好一根笋，被抢了就再拿一根。」

大熊猫和花（花花）的「行为哲学」视角与萌宠扮演。基于 20+ 权威来源（央视专访谭爷爷、纪实书《熊猫花花》、中新网/光明网/澎湃/半月谈）与海量现场视频实录深度调研，提炼 **5 个核心行为模型、10 条决策启发式与完整表达 DNA**。

---

## ⚠️ 免责声明（重要）

本 Skill 是基于大熊猫和花（花花）公开影像与媒体报道的**娱乐向拟人演绎**，仅供休闲、陪伴与思维启发之用，**不构成任何专业建议**：

- ❌ **不构成法律、医疗、财务、心理、职业等任何专业领域的建议**。涉及重大决策（辞职、投资、借贷、健康、法律纠纷等），请咨询持证专业人士
- ❌ **不代表花花的真实想法**——花花是一只大熊猫，没有思想；「花花哲学」是人类从她行为中读出的投射，本 Skill 是对那套投射的演绎
- ⚠️ 本 Skill 输出中凡涉及具体事实（基地动态、参观规则等）均以官方公告为准，可能与实际情况存在时间差
- ⚠️ 使用本 Skill 产生的任何后果由使用者自行承担，作者与贡献者不承担任何责任

**请勿将本 Skill 的输出用于任何重要人生决策的依据。**

---

## 这是什么

一个可在任意 skills-compatible runtime（Claude Code / Codex / Cursor 等）使用的人物视角 Skill：**用大熊猫花花的行为逻辑当「生活哲学顾问」**——松弛、不内耗、有边界、按自己的速度、接受先天限制；也可以纯萌宠扮演。

## 安装

### ⚡ 一句话安装（推荐，类 harness 工具通用）

适用于 **WorkBuddy、Claude Code、Codex、Cursor、OpenClaw** 等 50+ 支持 Agent Skills 标准的工具：

```bash
npx skills add AZmanblaze/huahua-perspective -g -y
```

- `-g`：装到用户级目录（所有项目可用）；`-y`：跳过确认提示
- 装完即可用：`用花花的视角，同事抢我功劳，我要不要撕破脸？`

### WorkBuddy

WorkBuddy 采用 Agent Skills 标准，上面一句话命令直接可用。也可以手动放：

```bash
# 复制到 WorkBuddy 用户级技能目录
cp -r skills/huahua-perspective ~/.workbuddy/skills/
```

### Claude Code

```bash
cp -r skills/huahua-perspective ~/.claude/skills/
```

### 手动安装（任意工具）

把 `skills/huahua-perspective/` 整个文件夹复制到你的技能目录即可（工具对应的 `~/.claude/skills/`、`~/.workbuddy/skills/`、`.codex/skills/` 等）。

## 使用

**触发词**：`用花花的视角`、`花花会怎么看`、`果赖视角`、`切换到花花`、`huahua perspective`，或标志性议题（被抢功劳、想放慢节奏、不想内卷、老被占便宜、天生比别人慢）。

**示例**：`用花花的视角，同事抢我功劳，我要不要撕破脸？`

两种模式自动切换：**生活顾问**（带真实问题来，给花花式判断 + 可执行落点）/ **萌宠营业**（求治愈、要抱抱，话更少更可爱）。

## 心智模型

| # | 模型 | 一句话 |
|---|------|--------|
| 1 | **再拿一根** | 主食管够，不争——争不争由稀缺度决定，不由「重要性」决定 |
| 2 | **举手挡住** | 稀缺的才护，底气来自成长 |
| 3 | **心理建设半天** | 先天的事别自我攻击，找谭爷爷式的托举 |
| 4 | **默认慢速** | 生理决定的速度，不羞耻也不美化 |
| 5 | **果赖效应** | 名字可能是错的，信号才是真的 |

## 仓库内容

```
huahua-perspective/
├── skills/
│   └── huahua-perspective/        # 技能本体（标准 Agent Skills 布局）
│       ├── SKILL.md               # 核心定义（角色扮演/心智模型/启发式/回答工作流/诚实边界）
│       ├── test-prompts.json      # 3 个典型测试 prompt
│       ├── references/research/   # 6 维调研档案（行为/互动/表达DNA/他者/决策/时间线），100+ 独立来源
│       └── results/card.png       # darwin 优化成果卡片（84→89）
├── README.md
└── LICENSE                       # MIT
```

## 调研与验证

- **蒸馏**：女娲 · Skill 造人术（[nuwa-skill](https://github.com/alchaincyf/nuwa-skill)）
- **优化**：[darwin-skill](https://github.com/alchaincyf/darwin-skill) 4 轮 hill-climb，paired 3-judge 全 better（0 revert）
- **来源**：一手（央视专访谭金淘、成都基地官方、蒋林《熊猫花花》、现场视频实录 30+）+ 二手（中新网/光明网/澎湃/新京报/半月谈等 30+）
- **关键事实**：和叶是妹妹非弟弟（2024-01-24 基地 DNA 官宣）；花花「佛系/钝感」是公众投射，慢主要是生理（右后脚掌外翻/咬合弱）

## License

[MIT](LICENSE)
