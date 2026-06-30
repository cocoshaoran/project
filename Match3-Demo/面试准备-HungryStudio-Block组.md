# HungryStudio Block 组前端面试准备文档

> **面试类型**：技术面 + 业务结合  
> **建议准备周期**：2 天（后天面试）  
> **候选人**：孙浩然  
> **关联工程**：本仓库 `block`（Cocos Creator 3.8.0 · Block Blast 类玩法复刻）

---

## 目录

1. [公司与产品认知](#1-公司与产品认知)
2. [岗位匹配与自我介绍](#2-岗位匹配与自我介绍)
3. [产品体验清单（必做）](#3-产品体验清单必做)
4. [本工程技术全景](#4-本工程技术全景)
5. [核心算法与源码精读](#5-核心算法与源码精读)
6. [业务 × 技术结合话术](#6-业务--技术结合话术)
7. [研发流程与框架设计](#7-研发流程与框架设计)
8. [热更新方案](#8-热更新方案)
9. [渲染与底层原理](#9-渲染与底层原理)
10. [性能优化专题](#10-性能优化专题)
11. [微信小程序专题](#11-微信小程序专题)
12. [AI Native 与 Vibe Coding](#12-ai-native-与-vibe-coding)
13. [项目经历 STAR 故事库](#13-项目经历-star-故事库)
14. [模拟面试 Q&A（30 题）](#14-模拟面试-qa30-题)
15. [白板/现场 coding 准备](#15-白板现场-coding-准备)
16. [反问清单](#16-反问清单)
17. [临考 48 小时计划](#17-临考-48-小时计划)
18. [速记卡片（面试当天 15 分钟）](#18-速记卡片面试当天-15-分钟)

---

## 1. 公司与产品认知

### 1.1 公司概况

| 项目 | 内容 |
|------|------|
| 公司 | HungryStudio（北京迦游网络），2021 年成立 |
| 赛道 | 全球休闲游戏，IAA（广告）变现为主 |
| 旗舰产品 | **Block Blast!**（国内名「快乐爱消除」） |
| HR 提及产品 | **「方块大爆炸」**——微信小程序版/国内渠道版，玩法同源 |
| 规模（公开数据） | DAU 7000 万+、MAU 3 亿+；年 A/B 实验 10000+ 次 |
| 投资动态 | 2025–2026 年腾讯洽谈入股（行业报道） |

### 1.2 产品核心玩法

- **操作**：拖拽多格方块（俄罗斯方块式 polyomino）放到棋盘上
- **消除**：某一行或某一列被填满 → 整行/整列消除
- **节奏**：无下落、无时间压力 → 「禅意解谜」体验
- **托盘**：底部 3 个候选形状，全部放完自动生成下一批
- **失败**：托盘还有块，但棋盘无任何合法放置位置

### 1.3 他们的「商业护城河」（面试必体现理解）

| 维度 | 说明 | 对研发的含义 |
|------|------|-------------|
| 体验平等 | 低配机、弱网也要流畅 | 包体、首屏、帧率、内存有硬指标 |
| 规则引擎 | 近 100 条嵌套子规则，动态调节难度/出块 | 逻辑必须配置化、可实验、可回滚 |
| Block AI | 用户行为模拟平台，上线前自动跑局 | 核心逻辑需 headless 可测 |
| A/B 文化 | 日均 300+ 并行实验 | UI/数值/算法/震动都可开关 |
| 多模式 | 经典无尽 + Adventure 96 关 + 副玩法 | 架构需模式扩展，不能写死 |

### 1.4 和本工程的关系

本工程是 **Block Blast 核心循环的 Cocos 复刻**，覆盖：棋盘、托盘、放置、消除、Combo、计分、引导、失败结算。  
**不包含**：动态难度、广告、A/B 框架、Block AI、冒险模式障碍。  
面试策略：**用本工程证明「链路吃透」，用行业认知证明「知道商业版难在哪」。**

---

## 2. 岗位匹配与自我介绍

### 2.1 匹配度分析

| 岗位要求（推断） | 你的对应经历 | 匹配度 |
|-----------------|-------------|--------|
| Cocos 休闲游戏 | 2d-x / Creator 2.x–3.x，10 年+ | ★★★★★ |
| 核心玩法开发 | 战舰帝国、捕鱼、战机、Block 复刻 | ★★★★★ |
| 性能优化 | 途游捕鱼 drawcall/内存、神奇植物园 GPU Instancing | ★★★★★ |
| 热更新 | 战舰帝国、途游聊天室从 0 搭建 | ★★★★★ |
| 小程序 | Cocos 微信发布链路熟悉，App 经验为主 | ★★★☆☆ |
| AI 开发 | 神奇植物园 Unity MCP + Cursor | ★★★★☆ |

### 2.2 一分钟自我介绍（背诵版）

> 面试官好，我是孙浩然，14 年移动游戏客户端经验，本科计算机专业。
>
> 技术栈以 **Cocos 和 Unity** 为主，Cocos 从 2d-x 到 Creator 3.x 都做过完整项目。职业生涯前期在战舰帝国负责引擎封装、热更新、核心玩法和长线运营，项目运营近 5 年、月流水峰值 7000 万+。中期在途游、域起做捕鱼、射击类项目的**性能优化和框架搭建**。近几年在猿辅导做 Unity 项目，包括混合容器、双引擎 OpenGL 状态隔离，以及神奇植物园的 **GPU Instancing 渲染优化**；最近也在用 **Cursor + MCP** 做 AI 辅助开发。
>
> 我对 Block 类休闲益智很感兴趣，研究了 Block Blast 类产品，并在 Cocos Creator 3.8 上梳理了从放置、消除到 Combo 判定的完整链路。希望把我在 **热更、性能、框架** 上的经验，和贵司 Block 组在 **数据驱动、A/B 实验、AI 模拟** 方向的工作结合起来。

### 2.3 可能被挑战的点 & 应答

| 挑战 | 应答要点 |
|------|----------|
| 最近在做 Unity，为什么来 Cocos 岗？ | Cocos 是主战场 10 年+；Unity 是业务需要；Block 组才是长期栈匹配 |
| 小程序经验少？ | 玩法逻辑同构；CC 微信分包/首包/存储 API 已梳理；App 性能经验可迁移 |
| 年龄偏大？ | 转优势：线上问题处理、架构判断、规范与协作；不是只写业务 |
| 没做过 IAA 广告？ | 做过 IAP/商业化 SDK；IAA 关键是体验不打断，和「体验平等」一致 |

---

## 3. 产品体验清单（必做）

### 3.1 体验任务（Day 1 完成，至少 30 分钟）

- [ ] 微信搜索「**方块大爆炸**」或「**快乐爱消除**」，各玩 15 分钟
- [ ] 记录以下观察（填在括号里，面试时用）：

| 观察项 | 你的笔记 |
|--------|----------|
| 棋盘尺寸 | （ ） |
| 拖拽吸附手感 | （ ） |
| 放置预览/高亮 | （ ） |
| 消除特效 + 音效 | （ ） |
| Combo 触发条件 | （ ） |
| 失败后的流程 | （ ） |
| 广告出现时机 | （ ） |
| 有无冒险/关卡模式 | （ ） |
| 设置项（震动/音效/色盲） | （ ） |

### 3.2 体验 → 技术映射（面试话术）

| 产品现象 | 对应技术 | 本工程模块 |
|----------|----------|-----------|
| 拖拽跟手 | touchId 防多指、坐标系转换、Y 轴上抬 200px | `UiTouch` |
| 放置预览 | 最近格吸附 + 半透明提示 | `ShapePlaceTest` + `MapCellHint` |
| 预消除提示 | 模拟放置后高亮将消行列 | `EliminateHint` |
| 消除爽感 | 行列特效 + 评价文案 + 震动 | `Eliminate` + `Effect` + `Shake` |
| Combo 节奏 | N 步窗口内连续消除 | `ComboJudge` |
| 失败结算 | 禁触摸 → 失败动画 → 结算 | `Lose` → `UiSettle` |

---

## 4. 本工程技术全景

### 4.1 技术栈

- **引擎**：Cocos Creator 3.8.0
- **语言**：TypeScript
- **资源**：resources Bundle（Prefab 合图 + JSON 配置）
- **平台**：可构建微信小游戏（builder 已配 subpackage）
- **持久化**：`sys.localStorage`（最高分、引导标记）

### 4.2 目录结构

```
assets/Script/
├── Game/
│   ├── Init/          Entry, Init, CfgLoader, Guide
│   ├── World/
│   │   ├── Map/       Map, MapInit, MapDraw, MapHelper
│   │   ├── Entity/    Block, Shape（工厂模式）
│   │   ├── Ctrl/      Place, Eliminate, Judge, Tray, Combo, Scoring...
│   │   └── Misc/      Player, ResMgr, Sound, Effect
│   └── Ui/            UiTouch, UiMain, Popup...
└── SL/                自研基础库（WeightProbability, Shake, Sound...）
```

### 4.3 启动流程

```
Entry.start()
  └─ Init.exe()
       ├─ AudioSettingsPersist.load()
       ├─ Player + PlayerPersist.loadScoreBest()
       ├─ UiTouch.init() / UiMain.init()
       ├─ CfgLoader.exe()          // 异步加载 shape.json
       │    └─ ResMgrInit.exe()     // 加载 Prefab 资源根
       │         └─ MapInit(8×8) + MapDraw()
       │              └─ Tray.init()
       │                   └─ Guide.exe()
       │                        └─ GameStart.exe()
       └─ Test.exe()
```

### 4.4 单局游戏循环

```
TouchStart → 选中 Tray 中形状（距离 < 120px）
TouchMove  → 跟手 + ShapePlaceTest + MapCellHint + EliminateHint
TouchEnd   → Place → Scoring(放置分) → Tray.gen() → Eliminate → ComboJudge → Judage.isLose()
```

### 4.5 架构特点（面试可主动讲）

**优点**
- 逻辑类职责清晰：`Place` / `Eliminate` / `Judage` 各自独立
- 数据与表现分离：`MapCell.block` 存逻辑，`Block.presentation` 管 Node
- 配置驱动：形状模板 + 权重在 `shape.json`

**可改进点（显 senior，主动提）**
- 单例过多（`Map.ins`、`Tray.ins`），测试和 A/B 注入不便
- 无事件总线，UI/音效/埋点耦合在 Controller 里
- 判死暴力枚举，规模扩大或 AI 模拟会成为瓶颈
- 节点 destroy 无对象池，高频消除有 GC 压力

---

## 5. 核心算法与源码精读

### 5.1 棋盘模型

- **尺寸**：8 × 8（`MapInit.exe`）
- **单元格**：`MapCell { coord, pos, block }`
- **坐标系**：左下角为 (0,0)，Y 向上（形状解析时 `lines.length - y - 1`）

### 5.2 形状配置

`assets/resources/Cfg/shape.json` 字段：

| 字段 | 含义 |
|------|------|
| Id | 形状 ID |
| Shape | 多行字符串，`1` 表示有块，`0` 表示空 |
| Probability | 出块权重 |

示例：Id=2 的 `"1\n1"` 是竖向 2 格（Domino）。

解析逻辑（`ShapeDataParse`）：按行扫描，非 `0` 字符生成 `Vec2(x, y)`。

### 5.3 放置吸附算法

**文件**：`Place.ts` → `ShapePlaceTest.getMatchMapCells`

**步骤**：
1. 取形状第一个 block 的世界坐标，转到 Map 本地空间
2. `hitCellEmpty`：遍历所有 cell，找距离 < 60px 且为空的最近格
3. 其余 block：`cell.coord + (block.coord - anchor.coord)` 映射
4. 任一越界或已占用 → 放置无效

**为什么不用每个 block 各自找最近格？**  
L 形、T 形等多格形状，逐 block 吸附会导致内部相对位置错位。

**业务关联**：吸附阈值 60px（格子 80px）决定「松手容错」，是 A/B 常调参数。

### 5.4 消除算法

**文件**：`EliminateCalc.ts`

```
calcRows: 每行所有 cell.block != null → 该行可消
calcCols: 每列同理
cells 用 Set 去重（十字交叉只消一次）
```

复杂度：O(W×H)，8×8 可忽略。

**扩展**：Adventure 模式有障碍格 → `cellsIgnore` 参数已预留。

### 5.5 失败判定

**文件**：`Judge.ts` → `Judage.isLose`

```
若 Tray 全空 → 未输
否则：对每个 Tray 形状，枚举棋盘每个 (x,y)
  若 Judage.getCells(shape, coord) 非 null → 还能放 → 未输
全枚举失败 → 输
```

复杂度：O(S × W × H × B)，S=形状数(≤3)，B=每形状 block 数。

**优化思路（面试加分）**：
- 位棋盘（64 bit 表示 8×8 占用）
- 预计算每种形状的 bitmask 旋转/翻转集合
- 只在 `Tray.gen()` 后检测，而非每步

### 5.6 出块策略

**文件**：`Tray.ts` → `ShapeExtract.weight()`

- 从 `CfgShape` 读权重 → `WeightProbability` 区间随机
- 颜色：`randomRangeInt(1, 7)` 独立随机

**对比 HungryStudio**：商业版是动态规则引擎 + Block AI 验证，demo 是静态权重。  
**业务话术**：「demo 验证了链路，商业版难在**死局率控制**和**玩家留存曲线**。」

### 5.7 Combo 与计分

**Combo 规则**（`ComboJudge.ts`）：
- 第一次消除：`counterCombo = 0`（还不算 Combo）
- 第二次连续消除：`counterCombo = 1` → 进入 Combo，UI 显示
- 每次消除重置 `counterMove = 3`
- 3 步内无消除 → Combo 中断

**计分**（`ScoringRule.ts`）：

| 场景 | 规则 |
|------|------|
| 非 Combo | 消除 1~6 行/列：10/20/60/120/200/300，更多 400 |
| Combo | `(nCombo + n + 1) × 10 × n`，n = 消除行列总数 |
| 放置 | 每格 +1 分（`Scoring.add(blocks.length)`） |

**业务关联**：计分曲线直接影响「高分成就感」和「广告前局时长」，是 A/B 核心变量。

### 5.8 反馈系统（业务价值极高）

| 消除行列数 | 评价文案 | 音效 |
|-----------|----------|------|
| 2 | Good | evaluation |
| 3 | Great | |
| 4 | Excellect | |
| 5 | Amazing | |
| 6 | Unbelievable | |

Combo 时：地图抖动（`Shake`）+ Combo 数字特效（`Effect.playCombo`）+ 连击音效。

**HungryStudio 会 A/B 的内容**：震动强度、文案、延迟、音效组合——本工程全有挂钩点。

---

## 6. 业务 × 技术结合话术

### 6.1 核心原则（面试金句）

> 「Block 类产品看起来简单，竞争力在**体验细节的累加**和**数据驱动的持续迭代**，不是消除算法本身。」

### 6.2 典型结合题应答模板

**Q：如果让你负责出块策略，你怎么做？**

```
业务目标：控制局时长、死局率、Combo 频率，提升留存和广告 ARPU
技术方案：
  1. 规则配置表远程下发（权重、禁出形状、强制补救块）
  2. 客户端 RuleEngine 纯函数，输入棋盘状态 → 输出 3 个形状 ID
  3. Block AI 离线跑 10 万局，校验死局率分布
  4. A/B 分桶，埋点带 experiment_id
  5. 异常回滚到上一版配置
```

**Q：拖拽手感怎么调优？**

```
业务：降低误操作挫败感，提高放置成功率
技术：
  - 吸附阈值（本工程 60px / 格 80px）
  - 拖拽 Y 轴上抬 200px 避免手指遮挡
  - MapCellHint 预览 + EliminateHint 预消除
  - touchId 单指锁定防误触
  - 可 A/B：阈值、上抬距离、预览样式、无效放置回弹曲线
```

**Q：失败体验怎么设计？**

```
业务：失败不能「劝退」，要想办法让玩家「再来一局」
本工程：Lose → 2s 失败动画 → UiSettle 结算
商业版可能 A/B：
  - 失败前给「复活/换块」机会（广告点）
  - 结算页展示「差 X 分破纪录」
  - 震动+音效强度
技术：Lose 流程需状态机，支持插入广告/复活模块
```

**Q：怎么做「体验平等」？**

```
- 包体：微信主包 < 4MB，资源分包
- 性能：目标 60fps，中端机内存 < 150MB
- 渲染：图集合批，对象池减少 GC
- 网络：核心玩法离线可玩，配置异步拉取
- 无障碍：色盲模式、音效提示（Block Blast 已有）
```

---

## 7. 研发流程与框架设计

### 7.1 HungryStudio 推断的研发流程

```
产品/数据提出假设
  → 策划配置 + 程序 Feature Flag
  → 开发（vibe coding 加速）
  → Block AI 模拟验证
  → 小流量 A/B
  → 数据达标全量 / 不达标回滚
```

### 7.2 框架设计原则（结合本工程谈演进）

| 原则 | 说明 | 本工程现状 | 建议演进 |
|------|------|-----------|----------|
| 配置驱动 | 数值/规则不 hardcode | shape.json ✓ | 远程 ConfigService |
| 逻辑可测 | 纯函数、无 Node 依赖 | EliminateCalc 接近 ✓ | Judge/Tray 抽纯函数 |
| 表现解耦 | 逻辑不直接操作 UI | 部分耦合 | EventBus |
| 模式扩展 | 经典/冒险/活动 | 仅经典 | GameMode 策略模式 |
| 实验友好 | 开关化 | 无 | ExperimentModule |

### 7.3 推荐架构演进（面试白板可画）

```
┌─────────────────────────────────────────┐
│              GameMode                    │
│  ClassicMode / AdventureMode / ...       │
├─────────────────────────────────────────┤
│  CommandLayer                            │
│  PlaceCommand / EliminateCommand / ...     │
├─────────────────────────────────────────┤
│  RuleEngine (纯函数, 可单测, AI 可调用)    │
│  BoardState / ShapeGenerator / Judge     │
├─────────────────────────────────────────┤
│  PresentationLayer                       │
│  MapView / TrayView / EffectView         │
├─────────────────────────────────────────┤
│  PlatformLayer                           │
│  Storage / Audio / Ad / Analytics        │
└─────────────────────────────────────────┘
```

---

## 8. 热更新方案

### 8.1 Cocos Creator 3.x 热更标准链路

```
1. 资源按 Bundle 拆分（本工程 resources 已是 Bundle）
2. 构建时生成 manifest（版本号 + 文件 MD5 + 大小）
3. 客户端启动对比本地/远程 manifest
4. 增量下载变更 Bundle 到可写目录
5. AssetManager.loadBundle 加载远程路径
6. 失败 → 回退本地内置版本
```

### 8.2 微信小游戏特化

本工程 `builder.json` 已配置：

```json
"wechatgame": {
  "compressionType": "subpackage",
  "isRemote": false
}
```

| 策略 | 说明 |
|------|------|
| 主包 | 启动脚本 + 核心 Prefab + 首屏资源 |
| 分包 | 按功能模块拆分（音效、皮肤、活动） |
| 远程资源 | CDN 加载非首屏 Bundle（`isRemote: true`） |
| 限制 | 主包 4MB、分包总计 20MB、远程资源需 HTTPS |

### 8.3 你的热更实战经验（重点讲）

**战舰帝国 / 途游聊天室**：
- 版本号 + 资源清单比对
- 增量下载 + MD5 校验
- 下载进度 UI + 断点续传
- 磁盘空间检测
- 兼容策略：旧客户端不能加载新格式资源
- 回滚：服务端切换 manifest 指针

**和业务结合**：Block 游戏 A/B 可能只改配置表或 Bundle，热更是实验基础设施。

---

## 9. 渲染与底层原理

### 9.1 Cocos Creator 2D 渲染管线（简述）

```
Scene Graph (Node Tree)
  → UITransform 计算世界矩阵
  → RenderRoot (Canvas/Batcher2D)
  → 按 Material/Texture 合批
  → WebGL DrawCall
```

### 9.2 本工程的渲染关注点

| 对象 | 类型 | 合批条件 |
|------|------|----------|
| Block | Sprite | 同图集 + 同 Material 可合批 |
| MapCellBg | Sprite | 静态，启动时创建 |
| Effect | Animation + Sprite | 动态 instantiate，打断合批 |
| Hint | Sprite | 频繁显隐 |

**DrawCall 优化**：
- Block 颜色差异导致不同 Texture → 合图到同一 Atlas
- 减少 Material 变体
- 静态背景不参与动态排序

### 9.3 底层原理常考题

**Q：Sprite 合批的条件？**  
同 Material、同 Texture、同 BlendMode、连续 RenderData、无中间打断节点。

**Q：instantiate 和 destroy 的性能影响？**  
触发 Node 创建/销毁、RenderData 重建、JS GC。高频消除应用 **NodePool**。

**Q：Canvas 的 RenderMode 区别？**  
Overlay / Camera：影响合批层级和 3D 交叉。

**Q：Cocos 坐标系转换链路？**  
本工程大量用到：`convertToWorldSpaceAR` → `convertToNodeSpaceAR`（Touch、Effect 定位）。

### 9.4 你的渲染深度案例

**神奇植物园 — GPU Instancing + CullingGroup**
- 问题：家园大量植物，DrawCall 和 CPU 变换瓶颈
- 方案：GPU Instancing 批量绘制 + CullingGroup 裁剪不可见植物
- 结果：帧率稳定，可扩展更多植物种类

**途游捕鱼 — Shader + 内存优化**
- 自定义 Shader 效果
- 资源加密、内存压缩、Spine 模块升级

**斑马 AI 课 — 双引擎 OpenGL 状态隔离**
- Cocos + Unity 混合容器
- 切换引擎前保存/恢复 GL 状态，避免黑屏/花屏

---

## 10. 性能优化专题

### 10.1 本工程性能分析

| 热点 | 现状 | 风险 | 优化 |
|------|------|------|------|
| 判死 | 全棋盘枚举 | 低（8×8） | 位棋盘 |
| 放置检测 | 每帧遍历 grid | 中 | 空间索引 / 只检附近 9 格 |
| 消除 | destroy 节点 | 中 | NodePool |
| Hint | instantiate | 低 | 预创建池 |
| Effect | instantiate + destroy | 中 | 对象池 |
| 音效 | 每次 load | 低 | 预加载 AudioClip |

### 10.2 小程序性能清单

- [ ] 首屏 < 3s（主包够小）
- [ ] 帧率 ≥ 30fps（目标 60）
- [ ] 内存 < 150MB（微信会杀进程）
- [ ] 避免每帧 GC（对象池、复用数组）
- [ ] 图片压缩（WebP / 合图）
- [ ] 音频格式与并发限制

### 10.3 性能优化 STAR

**S**：途游捕鱼内存和 DrawCall 过高，中低端机卡顿  
**T**：核心场景稳定 30fps+  
**A**：图集合批、资源加密减少冗余、Shader 优化、Spine 升级  
**R**：主流机型帧率达标，用户崩溃率下降  

---

## 11. 微信小程序专题

### 11.1 微信小游戏 vs 普通小程序

| 维度 | 微信小游戏 | 普通小程序 |
|------|-----------|-----------|
| 渲染 | Canvas/WebGL | WebView 组件 |
| 引擎 | Cocos/Laya/Egret 原生支持 | 需适配 |
| 包体 | 主包 4MB + 分包 | 主包 2MB |
| API | `wx.*` 游戏 API | 通用小程序 API |

### 11.2 Cocos 发布微信小游戏流程

```
1. 构建发布 → 微信小游戏
2. 配置 appid、分包、远程资源 CDN
3. 微信开发者工具预览/上传
4. 审核 → 发布
```

### 11.3 平台 API 适配层（面试可提方案）

```typescript
interface IPlatform {
  storageGet(key: string): string | null;
  storageSet(key: string, val: string): void;
  vibrateShort(): void;
  showRewardAd(): Promise<boolean>;
}
// 实现：WechatPlatform / NativePlatform / WebPlatform
```

本工程已用 `sys.localStorage`，迁移成本低。

### 11.4 和业务结合

- **IAA 变现**：激励视频（复活/翻倍）、插屏（局间）、Banner（谨慎）
- **广告时机**：不能打断拖拽操作；自然断点（失败结算、关卡切换）
- **分享**：Adventure 通关马赛克点阵图（Block Blast 已有，驱动社交传播）

---

## 12. AI Native 与 Vibe Coding

### 12.1 HungryStudio 的 AI 体系

| 层级 | 工具/平台 | 作用 |
|------|----------|------|
| 产品级 | Block AI Robot | 模拟真人游玩，验证平衡 |
| 研发级 | Vibe Coding（Cursor 等） | 加速开发，不限 token |
| 运营级 | A/B 框架 | 数据驱动决策 |

### 12.2 你的 AI 经验

**神奇植物园：Unity MCP + Cursor**
- MCP 让 AI 读取 Unity 场景/脚本上下文
- 用于：组件生成、Bug 修复、Editor 工具
- 工作流：**人写 spec → AI 生成 → 人 review → 真机验证**

### 12.3 Vibe Coding 最佳实践（面试重点）

```
✅ 适合 AI 做的：
  - 样板代码（UI 绑定、配置加载）
  - 单元测试生成
  - 性能优化建议 / 重构
  - Bug 定位（贴堆栈 + 上下文）
  - 文档 / 注释

❌ 必须人把控的：
  - 核心数值（计分/出块/判死）
  - 架构决策
  - 线上安全（热更回滚、兼容）
  - 最终 Code Review
```

### 12.4 结合本工程的 AI 示例（可现场讲）

**示例 1**：让 AI 为 `EliminateCalc` 写单元测试
```
输入：8×8 位棋盘状态
输出：应消除的行/列索引
验证：十字交叉去重、边界、空棋盘
```

**示例 2**：让 AI 实现 bitmask 版 `Judage.isLose`
```
输入：64-bit 占用掩码 + 3 个形状掩码
输出：boolean
价值：Block AI 可直接调用，无需跑 Cocos 引擎
```

**示例 3**：AI 辅助 A/B 配置
```
Prompt：「生成 5 组 shape 权重方案，约束：单局平均时长 3–5 分钟，死局率 < 15%」
人：审核约束 + Block AI 跑验证
```

### 12.5 态度金句

> 「AI 是加速器，不是替代品。14 年经验的价值在于知道**什么能交给 AI、什么不能**。」

---

## 13. 项目经历 STAR 故事库

### STAR 1：战舰帝国 — 热更新与长线运营

| | 内容 |
|---|------|
| **S** | 海战卡牌策略，多渠道联合运营近 5 年，月流水峰值 7000 万+ |
| **T** | 负责引擎搭建、热更新、核心功能、持续优化、多部门协调 |
| **A** | 封装 quick-cocos2d-x 中间层；实现热更新机制（版本比对、增量下载、校验回滚）；制定开发规范；渠道 SDK 接入；多语言版本 |
| **R** | 稳定运营 5 年，获 2015 金翎奖；热更体系支撑频繁版本迭代 |
| **业务结合** | 长线运营靠热更降本增效，和 HungryStudio A/B 迭代是同一逻辑 |

### STAR 2：神奇植物园 — GPU Instancing 渲染优化

| | 内容 |
|---|------|
| **S** | 模拟经营，家园需同屏展示大量植物 |
| **T** | 控制 DrawCall 和 CPU 开销，保证中低端机流畅 |
| **A** | GPU Instancing 批量渲染 + CullingGroup 视锥裁剪 |
| **R** | 帧率稳定，支持更多植物种类扩展 |
| **业务结合** | 「体验平等」的技术体现——不是旗舰机才流畅 |

### STAR 3：途游捕鱼 — 综合性能优化

| | 内容 |
|---|------|
| **S** | 捕鱼项目内存和 DrawCall 高，中低端机体验差 |
| **T** | 核心场景性能达标 |
| **A** | 资源加密、内存优化、DrawCall 合批、Shader 编写、Spine 升级、引擎级 Bug 修复 |
| **R** | 主流机型帧率稳定，崩溃率下降 |
| **业务结合** | 休闲游戏用户设备分布广，性能优化直接关联留存 |

### STAR 4：途游聊天室 — 项目基础框架从 0 搭建

| | 内容 |
|---|------|
| **S** | Cocos Creator 2.3 新项目，聊天 + 休闲游戏 |
| **T** | 搭建可扩展的基础框架 |
| **A** | 声网 SDK 调研、资源管理、热更新、UI 管理、数据管理、网络层、基础组件、Native 接口封装 |
| **R** | 团队可并行开发，后续功能模块快速接入 |
| **业务结合** | Block 组高频迭代需要框架支撑，不是每次从零写 |

### STAR 5：欢乐战机 — 子弹碰撞与多人同步

| | 内容 |
|---|------|
| **S** | 多人休闲射击，cocos2d-x-lua |
| **T** | 高精度子弹判定 + 多玩家在线同步 |
| **A** | 高效碰撞算法、状态机管理战机、网络同步方案 |
| **R** | 核心战斗体验流畅 |
| **业务结合** | 体现算法能力和网络经验（如 Block 组后续加实时功能） |

### STAR 6：斑马 AI 课 — 双引擎混合容器

| | 内容 |
|---|------|
| **S** | 客户端同时嵌入 Cocos2d-x、Unity、Cocos Creator 三个引擎 |
| **T** | 混合架构稳定运行 |
| **A** | 容器化嵌入、双引擎 OpenGL 状态隔离、双端通信、页面适配 |
| **R** | 混合开发模块稳定上线 |
| **业务结合** | 复杂工程驾驭能力；Block 组多模式扩展可能需要类似架构思维 |

---

## 14. 模拟面试 Q&A（30 题）

### 产品与业务（10 题）

**Q1：Block Blast 和传统俄罗斯方块的核心区别？**  
A：无时间压力、无自动下落；拖拽 polyomino 放置；满行/满列消除；3 个候选块循环。体验更「禅意」，适合碎片时间。

**Q2：为什么 HungryStudio 不做 IAP 而做 IAA？**  
A：用户基数大、门槛低；休闲短局适合广告自然断点；体验平等（不付费也能完整玩）；海量 DAU 下 IAA 总量可观。

**Q3：什么是「体验平等」？研发怎么落地？**  
A：所有玩家 regardless 设备/网络/能力都能流畅玩。技术上：包体控制、性能优化、无障碍（色盲模式）、弱网降级。

**Q4：A/B 测试对客户端架构的要求？**  
A：Feature Flag、配置远程化、埋点带 experiment_id、模块开关化、快速回滚、不影响未实验用户。

**Q5：Adventure 模式和经典模式的架构差异？**  
A：Classic：空棋盘 + 无尽；Adventure：预设障碍 + 关卡目标 + 96 关。共享 Board/Place/Eliminate，GameMode 层不同初始化和胜利条件。

**Q6：出块策略如何影响留存？**  
A：太难 → 频繁死局 → 挫败流失；太简单 → 无挑战 → 无聊。动态调节维持「接近死局但不死」的心流。

**Q7：Combo 系统的设计意图？**  
A：奖励连续消除，制造节奏高潮；音效/震动/视觉强化多巴胺；延长单局时长 → 更多广告机会。

**Q8：失败结算页的商业价值？**  
A：自然广告断点；展示分数/最高分激发「再来一局」；复活/换块激励视频。

**Q9：Block AI 解决什么问题？**  
A：上线前模拟大量对局，验证死局率/时长/难度曲线，减少上线后 bad case；2025 年称降低体验问题 50%+。

**Q10：如果让你做副玩法（如 Mahjong Blast），你怎么架构？**  
A：独立 GameMode + 独立 Bundle，共享 PlatformLayer（存储/广告/埋点），主玩法最小改动。

### 技术原理（10 题）

**Q11：描述一次完整的放置流程（代码级）。**  
A：UiTouch.onTouchEnd → ShapePlaceTest.getMatchMapCells → Place.exe（block 挂到 MapCell，销毁 Shape 根节点，Tray 槽位置 null）→ Scoring → Tray.gen → Eliminate → ComboJudge → Judage.isLose。

**Q12：消除时如何处理行列交叉？**  
A：EliminateCalc 用 Set<MapCell>，同一 cell 只消除一次。

**Q13：ShapePlaceTest 的吸附阈值如何影响体验？**  
A：阈值大 → 容易吸附但可能误放；阈值小 → 精确但操作疲劳。应可配置 A/B。

**Q14：WeightProbability 的原理？**  
A：权重累加形成区间，随机数落点选区间对应项。O(n) 查找，形状数少足够；大量规则可用 alias method O(1)。

**Q15：如何实现 headless 棋盘模拟（给 Block AI）？**  
A：抽离 BoardState 纯数据（8×8 数组），Place/Eliminate/Judge 实现为纯函数，不依赖 Cocos Node。

**Q16：Cocos Creator 3.x 资源加载流程？**  
A：resources.load / AssetManager.loadBundle → 引用计数 → instantiate Prefab → Node 入 Scene。

**Q17：localStorage 在小程序中的限制？**  
A：同步 API、上限约 10MB、键值字符串；大量数据应放服务端或文件存储。

**Q18：Tween 在本工程中的使用？**  
A：放置失败回弹（scale/position 0.2s）、消除得分延迟（combo 1.5s）、失败 2s 后结算、特效自动销毁。

**Q19：Guide 系统怎么实现的？**  
A：localStorage 标记是否完成；引导期间禁 Tray 生成、禁设置按钮；UiTouch.allowPlace 回调限制放置位置；完成后恢复。

**Q20：如果要支持 10×10 棋盘，改哪些地方？**  
A：MapInit 尺寸、MapDraw 背景、Judge 复杂度上升需优化、UI 布局适配、配置表不变。

### 架构与工程（10 题）

**Q21：本工程架构的最大问题？**  
A：单例 + 静态方法，不利于单测和 A/B 注入。应演进为 GameMode + Command + EventBus + ConfigService。

**Q22：如何做模块热更不影响核心玩法？**  
A：核心 Bundle 内置，实验 Bundle 远程加载；manifest 版本隔离；加载失败 fallback。

**Q23：对象池在本工程怎么加？**  
A：Block 节点池（Eliminate 时 recycle 而非 destroy）、Effect 池、Hint 池。Tray.gen 时从池取。

**Q24：如何做埋点？**  
A：PlatformLayer Analytics 接口；关键事件：game_start, block_place, line_clear(n), combo(n), game_over(score, duration)；带 experiment_id。

**Q25：Jenkins 打包流程你做过什么？**  
A：神奇植物园：自动化打包流水线；参数化构建、多渠道包、资源版本号自动递增。

**Q26：Cocos 和 Unity 混合开发的最大坑？**  
A：OpenGL 状态污染；需在引擎切换时 save/restore GL state；生命周期和内存管理。

**Q27：如何保证热更安全？**  
A：MD5 校验、HTTPS、版本兼容矩阵、灰度发布、一键回滚、异常监控。

**Q28：vibe coding 中你如何保证代码质量？**  
A：Spec 先行 → AI 生成 → 人 review 核心路径 → 单测 → 真机 → Code Review。

**Q29：配置文件放本地还是远程？**  
A：首包内置默认配置（离线可玩）+ 启动拉远程（A/B 覆盖）+ 本地缓存 + 版本号比对。

**Q30：你入职后 30 天计划？**  
A：Week1：熟悉代码/流程/Block AI/A/B 工具；Week2：接手小 Feature + 埋点；Week3：独立负责一个 A/B 实验全链路；Week4：性能/架构改进提案。

---

## 15. 白板/现场 coding 准备

### 15.1 可能的手写题

**题 1：实现 `canPlace(board, shape, x, y)`**

```typescript
function canPlace(board: boolean[][], shape: Vec2[], x: number, y: number): boolean {
  for (const block of shape) {
    const cx = x + block.x, cy = y + block.y;
    if (cx < 0 || cy < 0 || cx >= 8 || cy >= 8) return false;
    if (board[cy][cx]) return false;
  }
  return true;
}
```

**题 2：实现 `findFullLines(board)` → 返回满行和满列索引**

```typescript
function findFullLines(board: boolean[][]): { rows: number[], cols: number[] } {
  const rows: number[] = [], cols: number[] = [];
  for (let y = 0; y < 8; y++) {
    if (board[y].every(c => c)) rows.push(y);
  }
  for (let x = 0; x < 8; x++) {
    if (board.every(row => row[x])) cols.push(x);
  }
  return { rows, cols };
}
```

**题 3：实现 `isGameOver(board, shapes)` — 判断是否失败**

```typescript
function isGameOver(board: boolean[][], shapes: Vec2[][]): boolean {
  for (const shape of shapes) {
    for (let y = 0; y < 8; y++)
      for (let x = 0; x < 8; x++)
        if (canPlace(board, shape, x, y)) return false;
  }
  return true;
}
```

**题 4：位棋盘优化（加分项）**

```typescript
// 8×8 棋盘用一个 uint64 表示，bit=1 表示占用
function canPlaceBits(occupied: bigint, shape: Vec2[], x: number, y: number): boolean {
  for (const b of shape) {
    const cx = x + b.x, cy = y + b.y;
    if (cx < 0 || cy < 0 || cx >= 8 || cy >= 8) return false;
    if (occupied & (1n << BigInt(cy * 8 + cx))) return false;
  }
  return true;
}
```

### 15.2 代码阅读题（基于本工程）

面试官可能指着源码问：
- `Place.ts:27` 为什么 `Tray.ins.shapes[idx] = null` 而不是 splice？
- `EliminateHint.exe` 为什么先 calc 再 reset？
- `ComboJudge` 为什么第一次消除 counterCombo 是 0 不是 1？

**答案**：
1. 保持 3 槽位索引稳定，isEmpty 遍历判 null
2. calc 用 current Set 算预消除格，reset 恢复上次 last 的透明度
3. 设计为「连续两次消除才算 Combo1」，第一次消除只是开始计数

---

## 16. 反问清单

1. Block 组小程序与海外 App 是同仓库多平台构建，还是独立项目？
2. 出块/难度规则是客户端本地还是服务端下发？A/B 配置怎么注入客户端？
3. Block AI 在研发流程中处于哪个环节？客户端是否需要提供 headless 模拟接口？
4. 团队对微信小游戏的包体和首屏时间有怎样的硬性指标？
5. vibe coding 团队有没有 prompt 规范、review checklist 或 AI 生成代码的质量门禁？
6. 新人入职后的培养路径和第一个月预期是什么？
7. Block 组当前最紧迫的技术挑战是什么？（性能 / 架构 / 实验效率 / 副玩法？）

---

## 17. 临考 48 小时计划

### Day 1（明天）— 产品 + 代码

| 时段 | 任务 |
|------|------|
| 上午 | 玩「方块大爆炸/快乐爱消除」30min，填写 §3.1 体验表 |
| 上午 | 本地运行本工程，走完 Guide → 放置 → 消除 → Combo → 失败 |
| 下午 | 精读 5 个核心文件：`UiTouch.ts`、`Place.ts`、`EliminateCalc.ts`、`Judge.ts`、`Tray.ts` |
| 下午 | 背诵 §2.2 自我介绍 + 过一遍 §14 前 20 题 |
| 晚上 | 精读 §13 六个 STAR，每个练讲 2 分钟 |

### Day 2（面试日）— 模拟 + 冲刺

| 时段 | 任务 |
|------|------|
| 上午 | 手写 §15 四道题，限时 20 分钟 |
| 上午 | 模拟面试：找朋友或自问自答 30 题中的 10 题 |
| 下午 | 过 §18 速记卡片 |
| 面试前 30min | 再过一遍自我介绍 + 3 个 STAR + 5 个反问 |
| 面试前 | 检查手机电量、网络、安静环境（如线上） |

---

## 18. 速记卡片（面试当天 15 分钟）

### 三句话定位

1. **14 年 Cocos 老手**，热更/性能/框架是强项  
2. **Block 链路已吃透**（放置→消除→Combo→判死），知道商业版难在规则引擎和 A/B  
3. **AI native 对齐**：神奇植物园 MCP + Cursor，知道什么交给 AI、什么必须人控  

### 五个必记数字

- 棋盘 **8×8**
- 托盘 **3** 块
- Combo 窗口 **3** 步
- 吸附阈值 **60px**（格 **80px**）
- HungryStudio 年 A/B **10000+** 次

### 三个 STAR 关键词

1. 战舰帝国 → **热更 + 5 年运营**  
2. 神奇植物园 → **GPU Instancing**  
3. 途游捕鱼 → **DrawCall/内存优化**  

### 一个架构演进图（口述）

```
GameMode → Command → RuleEngine(纯函数) → Presentation → Platform
```

### 一句业务金句

> 「看起来是消除方块，实际上是在做**心流调节**和**体验细节的累加**。」

---

## 附录 A：关键源码索引

| 模块 | 文件路径 |
|------|----------|
| 入口 | `assets/Script/Game/Init/Entry.ts` |
| 初始化 | `assets/Script/Game/Init/Init.ts` |
| 触摸 | `assets/Script/Game/Ui/Main/UiTouch.ts` |
| 放置 | `assets/Script/Game/World/Ctrl/Place.ts` |
| 消除 | `assets/Script/Game/World/Ctrl/Eliminate.ts` |
| 消除计算 | `assets/Script/Game/World/Ctrl/EliminateCalc.ts` |
| 判死 | `assets/Script/Game/World/Ctrl/Judge.ts` |
| 出块 | `assets/Script/Game/World/Ctrl/Tray.ts` |
| Combo | `assets/Script/Game/World/Ctrl/Combo.ts` |
| 计分 | `assets/Script/Game/World/Ctrl/Scoring.ts` |
| 形状配置 | `assets/resources/Cfg/shape.json` |
| 权重随机 | `assets/Script/SL/Common/Miscellaneous/WeightProbability.ts` |

## 附录 B：参考资料

- [白鲸出海 · HungryStudio 专访](https://www.baijing.cn/article/50876)
- [36氪 · 腾讯洽谈投资 HungryStudio](https://36kr.com/p/3706617203732616)
- [BusinessWire · 70M DAU / 10000+ A/B](https://www.businesswire.com/news/home/20260108572322/en/Block-Blast-Scales-to-70M-DAU-as-Hungry-Studio-Runs-Over-10000-Experiments-in-a-Single-Year)
- 本工程：`package.json` → Cocos Creator 3.8.0

---

*文档生成日期：2026-06-27 · 祝面试顺利！*
