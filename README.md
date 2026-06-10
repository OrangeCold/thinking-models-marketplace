# 思维模型技能插件市场 🧠

**120 个经典思维模型 × 9 大领域 × 每个独立安装**

思维模型是理解世界、高效解决问题的快捷方式。本市场提供 120 个经典思维模型，每个模型封装为一个独立的 Claude Code 插件，用户可按需选择安装自己需要的思维模型。

## 领域分类

| 领域 | 模型数量 | 包含模型 |
|------|---------|---------|
| 一、沟通与表达 | 10 个 | PREP、SCR、SCQA、STAR、金字塔原理、SBI、5W2H、乔哈里视窗、非暴力沟通、7C |
| 二、任务执行与效率 | 13 个 | DOCA、PDCA、GTD、时间管理四象限、SMART、OKR、番茄工作法、艾维·利工作法、WOOP、RACI、看板、清单革命、吃那只青蛙 |
| 三、决策与问题解决 | 17 个 | 黄金圈法则、第一性原理、MECE、5 Why、六顶思考帽、系统思考、事前验尸、10/10/10、二阶思维、逆向思维、决策树、Cynefin、奥卡姆剃刀、汉隆剃刀、KT 决策法、德尔菲法、瓶颈理论 |
| 四、战略与商业模式 | 23 个 | SWOT、PEST、波特五力、3C、BCG、安索夫、商业模式画布、蓝海战略、价值链、VRIO、核心竞争力、飞轮效应、跨越鸿沟、精益创业、颠覆性创新、AARRR、RFM、KANO、STP、4P、长尾、网络效应、技术采用生命周期 |
| 五、领导力与管理 | 12 个 | GROW、情境领导、马斯洛、赫兹伯格、能力意愿矩阵、ADKAR、变革曲线、福格行为模型、习惯回路、双环学习、心流、平衡计分卡 |
| 六、学习与认知 | 9 个 | 费曼学习法、刻意练习、学习金字塔、DIKW、间隔重复、布鲁姆认知分类、批判性思维、知识诅咒、类比思维 |
| 七、创新与设计思维 | 7 个 | 设计思维、SCAMPER、迪士尼创意策略、横向思维、同理心地图、用户旅程地图、减法思维 |
| 八、心智模型与认知偏误 | 14 个 | 帕累托法则、幸存者偏差、损失厌恶、沉没成本、确认偏误、锚定效应、框架效应、邓宁-克鲁格、峰终定律、基本归因错误、光环效应、社会认同、宜家效应、稀缺心态 |
| 九、系统与投资智慧 | 15 个 | 复利思维、安全边际、能力圈、反脆弱、黑天鹅、杠铃策略、熵增定律、机会成本、比较优势、路径依赖、供需法则、引爆点、均值回归、生态位、冗余备份 |

## 安装方式

### 安装整个市场

```bash
# 将本仓库添加为 marketplace
claude plugins add-marketplace thinking-models-marketplace --source directory --path /path/to/this/repo

# 查看可用插件列表
claude plugins list --marketplace thinking-models-marketplace

# 安装单个思维模型
claude plugins install thinking-prep --marketplace thinking-models-marketplace

# 安装某个领域的所有模型
claude plugins install thinking-swot --marketplace thinking-models-marketplace
```

### 按需安装单个插件

每个思维模型都是一个独立插件，你可以只安装自己需要的：

```bash
# 安装 PREP 模型（沟通表达）
claude plugins install thinking-prep --marketplace thinking-models-marketplace

# 安装 SWOT 分析（战略商业）
claude plugins install thinking-swot --marketplace thinking-models-marketplace

# 安装第一性原理（决策分析）
claude plugins install thinking-first-principles --marketplace thinking-models-marketplace
```

## 使用方式

安装后，在 Claude Code 中直接使用对应的 skill：

```
/thinking-prep 用 PREP 模型帮我写一份项目汇报
/thinking-swot 用 SWOT 分析评估这个项目的可行性
/thinking-first-principles 用第一性原理分析这个技术选型
```

## 插件结构

```
思维模型skill/
├── .claude-plugin/
│   └── marketplace.json          # 市场配置
├── README.md                     # 本文件
├── plugins/
│   ├── communication/            # 沟通与表达
│   │   ├── prep/
│   │   ├── scr/
│   │   └── ...
│   ├── execution/                # 任务执行与效率
│   ├── decision/                 # 决策与问题解决
│   ├── strategy/                 # 战略与商业模式
│   ├── leadership/               # 领导力与管理
│   ├── learning/                 # 学习与认知
│   ├── innovation/               # 创新与设计思维
│   ├── cognitive-bias/           # 心智模型与认知偏误
│   └── systems/                  # 系统与投资智慧
```

## 许可证

MIT License
