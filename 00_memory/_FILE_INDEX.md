# 《卡牌诸天：从霍格沃茨开始》文件整理索引

> **最后整理时间**：2026-07-06
> **当前进度**：第5章已完成 | 累计字数约18,000字 | 完成率约0.7%

---

## ⚠️ 文档分类说明

本项目的 `00_memory/` 文档分为两类，使用前务必分清：

| 分类 | 标记 | 说明 | 示例 |
|------|------|------|------|
| **实时版** | 无特殊标记 | 记录当前实际进度，逐章更新，写作前必须核对 | `card_inventory.md`、`novel_state.md`、`world_state.md`、`character_tracker.md` |
| **规划版** | ⚠️ 规划版 | 基于85章规划的全卷蓝图，第6章起内容为规划参考，非实际进度 | `timeline.md`、`item_material_tracker.md`、`card_tracker.md`、`foreshadowing_tracker.md` |

---

## 目录结构

```
hp-card-novel/
├── 00_memory/                    # 记忆与设定文档（核心规划区）
│   ├── chapter_summaries/        # 章节摘要（逐章总结）
│   │   └── recent.md             # 最新章节摘要
│   ├── retrieval/                # 检索系统（元数据）
│   │   ├── chapter_meta/         # 单章元数据
│   │   ├── entity_chapter_map.json  # 实体-章节映射
│   │   └── story_index.json     # 故事索引
│   ├── 🔴 PRE_WRITE_PROTOCOL.md  # 🔴 写前必读强制协议（写作前必须加载）
│   ├── _FILE_INDEX.md            # 本文件 - 完整文件索引
│   ├── card_inventory.md         # 卡册库存（实时版，逐章实际快照）
│   ├── card_tracker.md           # 卡牌追踪（⚠️ 规划版，全卷规划）
│   ├── chapter_outline_vol1.md   # 第一卷章纲（42章压缩版，参考用）
│   ├── character_tracker.md      # 角色追踪器（实时版，全角色当前状态）
│   ├── foreshadowing_tracker.md  # 伏笔追踪器（⚠️ 规划版，全卷规划）
│   ├── idea_seed.md              # 创意种子（开书脑洞+禁区确认）
│   ├── item_material_tracker.md  # 物品与材料追踪（⚠️ 规划版，全卷规划）
│   ├── master_design.md          # 总设计大纲（核心设定，实时版）
│   ├── million_word_blueprint.md # 百万字蓝图（七卷总规模）
│   ├── next_chapter_task.md      # 下一章写作任务书（实时版）
│   ├── novel_findings.md         # 写作发现记录（问题与解决）
│   ├── novel_plan.md             # 主线规划（七卷全规划）
│   ├── novel_state.md            # 当前小说状态（实时版，进度追踪）
│   ├── outline_anchors.json      # 大纲锚点（结构化数据）
│   ├── story_graph.json          # 故事关系图
│   ├── style_anchor.md           # 风格锚点（写作风格要求）
│   ├── timeline.md               # 时间线（⚠️ 规划版，全卷规划）
│   └── world_state.md            # 世界观状态（实时版，当前世界情况）
├── 02_knowledge_base/            # 知识库（参考资料）
│   ├── 12_style_skills.md        # 写作风格技巧总结
│   ├── asoiaf_magic.md           # 冰与火之歌魔法体系
│   ├── assassinscreed_magic.md   # 刺客信条魔法/刺客体系
│   ├── bloodborne_magic.md       # 血源诅咒魔法体系
│   ├── card_system_design.md     # 万界卡牌录完整设计
│   ├── character_usage_guide.md  # 原著角色使用指南
│   ├── cthulhu_magic.md          # 克苏鲁魔法体系
│   ├── darksouls_magic.md        # 黑暗之魂魔法体系
│   ├── eldenring_magic.md        # 艾尔登法环魔法体系
│   ├── fengshen_magic.md         # 封神演义魔法体系
│   ├── hogwarts_legacy_spells.md # 霍格沃茨之遗咒语列表
│   ├── hp_movie_plot.md          # HP电影剧情概要
│   ├── hp_spells.md              # HP全咒语列表
│   ├── journeywest_magic.md      # 西游记魔法体系
│   ├── liaozhai_magic.md         # 聊斋魔法体系
│   ├── lotr_magic.md             # 魔戒魔法体系
│   ├── magic_isolation_rules.md  # 跨世界魔法隔离规则
│   ├── narnia_magic.md           # 纳尼亚传奇魔法体系
│   ├── norse_magic.md            # 北欧神话魔法体系
│   ├── shanhaijing_magic.md      # 山海经魔法体系
│   ├── skellige.md               # 巫师3史凯利杰资料
│   ├── skyrim_magic.md           # 上古卷轴5天际魔法体系
│   ├── typemoon_magic.md         # 型月魔法体系
│   ├── witcher3_magic.md         # 巫师3魔法体系（法印/炼金）
│   ├── world_building.md         # 世界观构建笔记
│   ├── wow_magic.md              # 魔兽世界魔法体系
│   └── writing_style_guide.md    # 写作风格指南
├── 03_manuscript/                # 正文原稿（已完成章节）
│   ├── 第1章-死亡与新生.md
│   ├── 第2章-半年.md
│   ├── 第3章-猫头鹰邮差.md
│   ├── 第4章-书册与献祭.md
│   └── 第5章-麦格教授.md
└── 04_editing/                   # 审核工件（逐章审核结果）
    └── gate_artifacts/
        ├── ch001/                # 第1章审核
        ├── ch002/                # 第2章审核
        ├── ch003/                # 第3章审核
        ├── ch04/                 # 第4章审核
        └── ch05/                 # 第5章审核
```

---

## 🔴 写前必读：PRE_WRITE_PROTOCOL

**每次写新章节前，必须按顺序读取以下 P0-P8 文件，确保一致性：**

| 优先级 | 文件 | 用途 |
|--------|------|------|
| P0 | `idea_seed.md` | 核心信息（目标读者、写作风格、禁区） |
| P1 | `master_design.md` | 总设计大纲（主角设定、系统规则、A/B/C配额、禁区） |
| P2 | `novel_plan.md` | 主线规划（七卷结构、HP原著节点处理原则） |
| P3 | `character_tracker.md` | 角色当前状态（主角+所有出场角色） |
| P4 | `style_anchor.md` | 风格参数（句长、对话/描写比例、质感要求） |
| P5 | `novel_state.md` | 当前进度（字数、已完成章节摘要） |
| P6 | `card_inventory.md` | 当前卡册库存（实时，必须核对） |
| P7 | `world_state.md` | 当前世界观状态（时间点、系统解锁状态） |
| P8 | `next_chapter_task.md` | 下一章任务（分镜、节奏、必须体现/禁止事项） |

**详细协议**：见 `00_memory/PRE_WRITE_PROTOCOL.md`

---

## 实时版文档（写作前必须核对）

| 文档 | 追踪内容 | 更新频率 |
|------|----------|----------|
| `novel_state.md` | 当前进度、已写章节、字数统计 | 每章更新 |
| `card_inventory.md` | 卡册逐章库存快照（实际持有卡牌） | 每章更新 |
| `character_tracker.md` | 角色当前状态（主角+配角） | 每章更新 |
| `world_state.md` | 当前世界观各方状态 | 每章更新 |
| `next_chapter_task.md` | 下一章写作任务书 | 每章更新 |

## 规划版文档（⚠️ 仅供参考，非实际进度）

| 文档 | 追踪内容 | 说明 |
|------|----------|------|
| `timeline.md` | 全卷时间线规划 | 第6章起为规划参考 |
| `item_material_tracker.md` | 全卷物品追踪 | 第6章起为规划参考 |
| `card_tracker.md` | 全卷卡牌追踪 | 第6章起为规划参考 |
| `foreshadowing_tracker.md` | 全卷伏笔追踪 | 第6章起为规划参考 |

---

## 核心设计文档（按阅读顺序）

| 优先级 | 文件 | 用途 | 状态 |
|--------|------|------|------|
| 1 | `master_design.md` | 总设计大纲（主角设定+卡牌系统+七卷结构+角色体系） | ✅ 完成 |
| 2 | `idea_seed.md` | 创意种子（一句话脑洞+核心冲突+禁区确认） | ✅ 完成 |
| 3 | `novel_plan.md` | 主线规划（七卷全卷规划+成长路线+写作约束） | ✅ 完成 |
| 4 | `million_word_blueprint.md` | 百万字蓝图（总规模+卷章分配+系统进化时间线） | ✅ 完成 |
| 5 | `chapter_outline_vol1.md` | 第一卷章纲（42章压缩版，参考用） | ✅ 完成 |
| 6 | `character_tracker.md` | 角色追踪器（主角+全角色详细设定） | ✅ 完成 |
| 7 | `style_anchor.md` | 风格锚点（语言参数+质感要求+禁忌风格） | ✅ 完成 |
| 8 | `PRE_WRITE_PROTOCOL.md` | 🔴 写前必读强制协议 | ✅ 新增 |

---

## 当前进度状态（截至第5章完成）

### 正文完成情况

| 章节 | 标题 | 完成时间 | 字数 | 节奏档位 | A/B/C触发 |
|------|------|----------|------|----------|-----------|
| 第1章 | 死亡与新生 | 2026-07-03 | ~3,200 | 慢档 | 无 |
| 第2章 | 半年 | 2026-07-03 | ~3,200 | 慢档 | 无 |
| 第3章 | 猫头鹰邮差 | 2026-07-03 | ~3,200 | 慢档 | B×1（HP世界确认） |
| 第4章 | 书册与献祭 | 2026-07-04 | ~3,200 | 慢档 | 无 |
| 第5章 | 麦格教授 | 2026-07-04 | ~5,000 | 慢档 | 无 |

**累计**：5章 / 约18,000字

### 卡牌库存（第5章末）

| 类型 | 数量 | 备注 |
|------|------|------|
| 物品卡牌 | 12 | 含魔杖（稀有）、录取信、衣物、工具、金钱等 |
| 魔法卡牌 | 4 | 荧光闪烁+熄灯咒+修复如初+开锁咒，全部普通品质 |
| 知识卡牌 | 0 | 诸天穿越前无 |
| 生物卡牌 | 0 | 卷一暂无 |
| 基础材料 | 2 | 献祭旧手表+旧毛衣产出 |

### 已解锁系统功能

| 功能 | 解锁章节 | 状态 |
|------|----------|------|
| 物品收纳 | 第1章 | ✅ |
| 献祭炉 | 第2章 | ✅ |
| 魔法卡牌提取 | 第3章 | ✅ |
| 品质/词条框架显示 | 第4章 | ✅ |
| 词条合成 | 卷二 | ⛔ 未解锁 |
| 卡牌升级 | 卷二 | ⛔ 未解锁 |
| 副本之镜 | 卷一第40章 | ⛔ 未解锁 |
| 合成台 | 卷一末 | ⛔ 未解锁 |
| 词条锻造台 | 卷三 | ⛔ 未解锁 |

### A/B/C 配额使用（第一卷）

| 配额 | 定义 | 已触发 | 冷却要求 | 状态 |
|------|------|--------|----------|------|
| A | 主线实质推进 | 0次 | 触发后3章冷却 | ✅ 可用 |
| B | 关系决定性升级 | 1次（第3章） | 触发后5章冷却 | ⛔ 冷却中（还需冷却4章） |
| C | 核心秘密完整揭露 | 0次 | 触发后10章冷却 | ✅ 可用 |

---

## 快速导航

- **开始写作下一章**：必须按 `PRE_WRITE_PROTOCOL.md` 顺序加载所有 P0-P8 文件
- **核对设定**：`master_design.md` + `character_tracker.md`
- **查阅魔法**：`02_knowledge_base/hp_spells.md`
- **诸天资料**：对应世界的魔法体系文件
- **审核结果**：`04_editing/gate_artifacts/` 对应章节文件夹