# media-archive-orchestrator

影音整理总管 - 06_01_media-archive-orchestrator（影音资料整理任务分诊与子技能路由）

## 这个技能做什么

影音资料整理总管（调度中心）。当用户提出任何「整理照片/视频/影音资料」类任务时，本 Skill 是总入口：先做任务分诊，判断属于哪个子 Skill 的职责，再路由到对应子 Skill 执行；也负责共享规则（命名公式/双轨制/人物口径/识别阈值）与工作记录（进度/待办/数据地图）的维护。

## 什么时候会触发

- 继续整理影音资产
- 今天要整理照片
- 下一步做什么
- 整理进度
- 开工前准备
- 某批照片怎么处理
- 按主题/人物/时间找素材
- 洗照片
- 年度精选。子 Skill 家族：media-ingest（采集入库）
- file-naming-workflow（命名+打标分类）
- media-face（人物识别）
- media-dedup（盘点去重）
- media-sync（备份同步含百度云）
- media-curate（精选剪辑）。

## 安装

把本仓库整个目录放进你的 agent 技能目录（agent 读取 `SKILL.md` 的目录）：

```
<你的技能目录>/
└── media-archive-orchestrator/
    ├── SKILL.md
    └── ...
```

常见位置：Claude Code 的 `~/.claude/skills/`，豆包 Agent 模式的 `.user_skills/`。放好后重开一轮对话即可被识别。

## 目录结构

```
media-archive-orchestrator/
  ├── assets/
  ├── references/
  │   ├── data-map.md
  │   ├── progress.md
  │   └── rules.md
  ├── scripts/
  ├── .gitignore
  ├── LICENSE
  ├── README.md
  ├── SKILL.md
  └── repo-name.txt
```

## 说明

- `scripts/`：可直接运行的脚本，依赖见脚本头部注释。
- `references/`：细则与模板，`SKILL.md` 会按需引用。

## 使用

不需要记命令：在对话里描述任务，agent 命中 `SKILL.md` 里的触发条件后会自动按其中流程执行。
也可以直接点名使用本技能。

## 许可

MIT
